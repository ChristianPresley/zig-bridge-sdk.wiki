# Threat Model

<!-- ste: descriptive | reviewed: 2026-10-07 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.4.0-stack@cda66dc bridge-sdk=0.0.0@af8a15d -->

This page maps the security requirements of the bridges to their modules and tests. It uses the security guidance of the specification<sup>[1](#ref-1)</sup>. The threat model of zig-sdk covers the SDK itself<sup>[2](#ref-2)</sup>. Each row of milestones M1 to M3 names the tests that check it. The rows of milestone M4 are a plan, and the repository does not have their tests yet. The repository file `SECURITY.md` tells you how to report a vulnerability.

**Applies to:** zig-bridge-sdk at milestone M3 (`main` at `af8a15d`) and the `vscode` bridge, with zig-sdk at commit `cda66dc`. Each row applies from the milestone that it names.

## Trust boundaries

The `vscode` bridge is a stdio server for Visual Studio Code (VS Code) and a client of the upstream server. VS Code and the user are on the trusted side. The upstream server and its authorization server are on the other side. The bridge checks each message from the upstream server before VS Code, the browser or the token store gets it.

| Party | Trust | Reason |
| --- | --- | --- |
| The user | Trusted | The user writes the configuration of the bridge and answers each prompt of VS Code. |
| VS Code | Trusted | VS Code starts the bridge, shows each elicitation and each sampling request to the user, and asks for consent. |
| The bridge | The boundary | The bridge does each check that the specification gives to a client when VS Code does not do it. |
| The upstream server | Not trusted | It can send any message, also a message that breaks the specification. |
| The authorization server of the upstream server | Not trusted | The metadata of the upstream server names it, so the upstream server controls the authorization URL. |
| Other accounts and processes on the host | Not trusted | They can connect to a loopback port, read the process list and read files without protection. |

## Defaults

| Setting | Default | Why | State |
| --- | --- | --- | --- |
| Standard output | JSON-RPC lines only. Logs go to standard error. | Other text on standard output breaks the stdio connection<sup>[3](#ref-3)</sup>. | Done (M1) |
| Logs | No arguments and no results of a request, and no command line. A line can name a method, a request id, a tool or an error message. Each line of the bridge starts with the tag `mcp-bridge-vscode`. With `--log-level debug`, one line for each upstream exchange tells the method, the round, the outcome and the time. | VS Code shows standard error in its Output channel. | Done (M1) |
| Secrets in logs | No header values, no tokens and no loopback query. | VS Code shows standard error in its Output channel. | Planned (M4) |
| Errors of the bridge | A fixed text, a code and `data.cause`. Never the standard error text of the child and never a secret. An error of the upstream server keeps its own message. | The model in VS Code also gets the error message. | Done (M1) |
| Secrets on the command line | None. Header secrets come from `--header-env`, and the client secret comes from `MCP_BRIDGE_CLIENT_SECRET`. | VS Code logs the command line, and the process list shows it. A stdio server gets its credentials from the environment<sup>[4](#ref-4)</sup>. | Planned (M4) |
| Upstream URL | `https`, or `http` to a loopback host only. | Tokens never cross the network as plain text. | Planned (M4) |
| Insecure options | None in the shipped executable: no `--allow-http`, no `--insecure` and no `--headless`, also not through an environment variable. | A configuration cannot disable the checks of TLS or of the redirect. | Planned (M4) |
| Browser | The bridge opens it directly only for the first sign-in, before `notifications/initialized`. | For each later sign-in, VS Code asks the user for consent first. | Planned (M4) |
| Redirect URI | `http://127.0.0.1:<port>/callback` at a fixed port. | A loopback redirect stays on the host<sup>[5](#ref-5)</sup>. | Planned (M4) |
| Token store | The keychain of the host, then an encrypted file with a key from outside its directory, then memory. | A token never goes to disk without encryption. | Planned (M4) |

## Process and command line threats

The Test column names each test file and the names of the tests in it. A row of M4 tells the planned test.

| Requirement | Module | Test | State |
| --- | --- | --- | --- |
| Only JSON-RPC lines go to standard output, and the bridge exits at the end of its input | `bridges/vscode/main.zig`, `src/bridge/Frontend.zig` | `test/process_test.zig`: `a session gives one JSON-RPC message for each line, and the bridge stops at the end of stdin while idle`, `the bridge stops at the end of stdin during a slow tools/call, and the child process stops`, `the bridge stops at the end of stdin while its requests to VS Code wait for answers`. These three tests check the exit in `2 × shutdown_grace + 2 s`. In the same file, `with --log-level debug, stdout has only JSON-RPC messages, and each stderr line of the bridge has the tag` checks stdout at the debug level. `bridges/vscode/test/notify_test.zig`: `the end of the input while the listener waits to open a new stream: run returns at once`. | Done (M1) |
| The log of the bridge has no arguments and no results of a request, and each stderr line of the bridge has the tag `mcp-bridge-vscode` | `src/bridge/log.zig`, `src/bridge/Upstream.zig`, `src/bridge/Frontend.zig` | `test/process_test.zig`: `with --log-level debug, stdout has only JSON-RPC messages, and each stderr line of the bridge has the tag`. A marker value in a tool argument never occurs in a stderr line of the bridge. | Done (M1) |
| The bridge never logs header values, tokens, the loopback query or the command line | `bridges/vscode/main.zig`, `src/bridge/Upstream.zig` | Planned: a marker value in each secret and in the command line never occurs in the log. | Planned (M4) |
| An error message of the bridge has a fixed text, a code and `data.cause`, and no output of the child and no secret | `src/bridge/translate.zig` | `src/bridge/translate.zig`: `error table`, `error table covers each member of RequestError`. `bridges/vscode/test/negative_test.zig`: `the error table: each failure of the upstream client gets its code, message and cause`. | Done (M1) |
| A secret header value comes from the environment through `--header-env Name=VAR`, and error messages name only the header | `bridges/vscode/main.zig` | Planned: a missing environment variable. | Planned (M4) |
| The client secret comes only from `MCP_BRIDGE_CLIENT_SECRET`, never from the command line | `bridges/vscode/main.zig`, `src/bridge/oauth.zig` | Planned: sign-in with `--client-id` and the secret from the environment, at an authorization server without dynamic registration. | Planned (M4) |
| The bridge refuses the reserved header names `host`, `connection`, `content-length`, `transfer-encoding`, `accept`, `content-type`, `accept-encoding`, `dpop` and `mcp-*` | `bridges/vscode/main.zig` | Planned: each reserved name gives an error. | Planned (M4) |
| A static `Authorization` header and OAuth cannot occur together, so two `Authorization` headers never go out | `bridges/vscode/main.zig`, `src/bridge/Upstream.zig` | Planned: the bridge refuses the two together. | Planned (M4) |
| An `http` upstream URL is valid only for a loopback host | `bridges/vscode/main.zig` | Planned: an `http` URL for a host that is not loopback gives an error. | Planned (M4) |

## Upstream threats

| Requirement | Module | Test | State |
| --- | --- | --- | --- |
| When the upstream child process stops, each request in flight gets -32603 and the bridge exits with code 1 | `src/bridge/Upstream.zig`, `src/bridge/Frontend.zig`, `bridges/vscode/main.zig` | `test/process_test.zig`: `a crash of the upstream server fails the call in flight with -32603, and the bridge exits with code 1`, `a crash of the upstream server while no request is in flight makes the bridge exit with code 1`, `a crash of the upstream server while a request of the bridge waits fails the calls, and the bridge exits with code 1`, `the upstream server ends its listen stream at its shutdown: VS Code gets no notifications/cancelled, and the bridge exits with code 1`. | Done (M1) |
| Every upstream request has a finite time limit, so a frame that the zig-sdk client drops cannot block a request without end | `src/bridge/Frontend.zig`, `src/bridge/Upstream.zig` | `src/bridge/Frontend.zig`: `the timeouts by method`. `bridges/vscode/test/negative_test.zig`: `the error table: each failure of the upstream client gets its code, message and cause`. In that test, a scripted upstream does not answer, and the bridge answers -32603 with the cause `timeout`. | Done (M1) |
| An upstream that never answers `server/discover` gives an `initialize` error, and the bridge stays alive | `src/bridge/Frontend.zig` | `bridges/vscode/test/lifecycle_test.zig`: `an upstream process that never answers server/discover`, `server/discover without a response in a time limit below one second`. `test/process_test.zig`: `an upstream server that closes its stdout and continues to run fails initialize, and the bridge stops it`. | Done (M1) |
| The reader never blocks. Over the limit of requests in flight, a new request gets -32603 at once. | `src/bridge/Frontend.zig` | `src/bridge/Frontend.zig`: `the reader rejects a request at the limit, and a canceled request gets no response`, `at the limit of requests in flight, the answers of the client still reach their requests`. | Done (M1) |
| A bad line gets an error with the id of the request. For a line that is too long, the bridge finds the id in a bounded start or end of the line. | `src/bridge/Frontend.zig` | `src/bridge/Frontend.zig`: `the line reader keeps the start and the end of a line that is too long`, `recoverId finds the id of the top-level object`, `recoverTrailingId finds the id at the end of the top-level object`. `bridges/vscode/test/negative_test.zig`: `lines that are not valid get an error with the id of the request`, `the reader answers lines that are not valid, with a small buffer and with a large buffer`. The lines are malformed, oversized, invalid UTF-8 and lone surrogate lines. | Done (M1) |
| A request before `initialize` gets a fixed answer. A second `initialize` gets -32600, and the bridge never builds the client again. | `src/bridge/Frontend.zig` | `src/bridge/Frontend.zig`: `the lifecycle before initialize`, `the initialize result for VS Code, and a second initialize`, `two initialize requests at the same time give one result`. `bridges/vscode/test/lifecycle_test.zig`: `before initialize, the bridge answers ping and setLevel, and refuses other requests`. | Done (M1) |
| The stdio callback of the upstream client gives only `notifications/message` to the bridge. Thus a `notifications/cancelled` of the upstream server at its stop never reaches VS Code. | `src/bridge/Upstream.zig` | `src/bridge/Upstream.zig`: `the stdio callback gives only the valid log messages to on_log`. `test/process_test.zig`: `the log messages of the upstream server reach VS Code at the level of logging/setLevel, and no cancellation of the upstream server does`. | Done (M1). M3 added the log messages. |
| The bridge removes a `nextCursor` that is not a string. VS Code asks for the next page while `nextCursor` has a value, so a `null` value makes it loop. | `src/bridge/translate.zig` | `src/bridge/translate.zig`: `shape result removes a nextCursor that is not a string from a list`. `bridges/vscode/test/forward_test.zig`: `the pages of tools/list never have a nextCursor that is null`. `bridges/vscode/test/negative_test.zig`: `the results of a scripted upstream server lose the members of revision 2026-07-28`. | Done (M1) |
| An array schema without `items` gets `items: {}`. One such schema can make VS Code drop every tool of the server or fail each chat request<sup>[6](#ref-6)</sup>. | `src/bridge/translate.zig` | `src/bridge/translate.zig`: `normalize a bare array` and the other `normalize` tests. `bridges/vscode/test/forward_test.zig`: `each array schema of a tool gets items, thus Copilot accepts the tool`. The CI job `interop` also checks each `inputSchema` against draft-07. | Done (M1) |
| An upstream error -32042 does not go to VS Code without a change, because VS Code opens each URL in its `data.elicitations` | `src/bridge/translate.zig` | `src/bridge/translate.zig`: `upstream errors pass unchanged except -32042`. `bridges/vscode/test/negative_test.zig`: `a canceled request gets no response, and an upstream error goes to VS Code unchanged`. The error -32042 gives -32603 without data. | Done (M1) |
| For an HTTP upstream, the bridge removes `http:`, `https:` and `file:` icons. A `file:` icon of a remote server must not get the trust of a local process. | `src/bridge/translate.zig` | Planned: no `file:` or `http:` or `https:` icon reaches VS Code. | Planned (M4) |

## Input request threats

With `allow_input_required`, the zig-sdk client gives the input requests to the bridge before `answerInput` runs<sup>[7](#ref-7)</sup>. So the bridge must do the checks of `answerInput` itself, before anything goes to VS Code. If a check fails, the bridge sends nothing of that round to VS Code. The original request then gets -32603, and its `data.detail` names the key of the input request.

| Requirement | Module | Test | State |
| --- | --- | --- | --- |
| An input request uses only a mode or a capability that VS Code declared: the elicitation mode, `sampling` or `roots` | `src/bridge/input.zig` | `src/bridge/input.zig`: `check refuses an input request that the client did not declare`. `bridges/vscode/test/input_test.zig`: `input kinds that the client did not declare never go to the client`. | Done (M2) |
| A URL elicitation has a valid absolute URL with `https`, or `http` to a loopback host. The bridge also refuses a backslash, and user information in an `http` URL. For another URL, such as `file:`, `vscode:`, `command:`, `javascript:` or `data:`, the bridge sends the action `decline` to the server and logs a warning. | `src/bridge/input.zig` | `src/bridge/input.zig`: `urlAllowed accepts https and loopback http only`, `a round answers a refused URL with decline and does not ask`. `bridges/vscode/test/input_test.zig`: `a URL that the bridge refuses never goes to VS Code, and the upstream server gets decline`. | Done (M2) |
| A sampling request with `tools`, `toolChoice` or a tool content block fails, because VS Code declares no `sampling.tools`. The messages must pass `checkSamplingMessages`. | `src/bridge/input.zig` | `src/bridge/input.zig`: `check refuses sampling with tools without sampling.tools`. `bridges/vscode/test/input_test.zig`: `sampling with tools: VS Code declares no sampling.tools, thus VS Code never gets it`. | Done (M2) |
| An answer has `content` only for accept, and never for the accept of a URL elicitation. Accepted form content must match `requestedSchema`. | `src/bridge/input.zig` | `src/bridge/input.zig`: `shapeAnswer: elicitation results lose the content that they must not have`, `shapeAnswer: accepted form content must be valid against the requested schema`. `bridges/vscode/test/input_test.zig`: `accepted content that is not valid against the requestedSchema fails the call, and nothing goes upstream`. | Done (M2) |
| Only `file://` roots go to the server<sup>[8](#ref-8)</sup> | `src/bridge/input.zig` | `src/bridge/input.zig`: `shapeAnswer: sampling and roots`. `src/bridge/Frontend.zig`: `roots: only file URIs go upstream`. `bridges/vscode/test/input_test.zig`: `roots: VS Code's roots that are not file URIs do not go upstream, and an error of VS Code fails the call`. | Done (M2) |
| A round has at most 16 input requests (`max_input_requests_per_round`) | `src/bridge/input.zig`, `src/bridge/Frontend.zig` | `src/bridge/input.zig`: `a round with too many input requests or a failed check asks nothing`. `src/bridge/Frontend.zig`: `a round with more input requests than the limit sends nothing to the client`. `bridges/vscode/test/input_test.zig`: `the input requests of one round go to VS Code at one time, and a round above the limit sends nothing`. | Done (M2) |
| A request has at most `mrtr_max_rounds_client` rounds | `src/bridge/Frontend.zig` | `src/bridge/Frontend.zig`: `the rounds stop at the limit of the upstream client`. | Done (M2) |
| A URL that the user accepted does not open again. If a later round asks for it again, VS Code gets one form elicitation with "Continue". | `src/bridge/input.zig` | `src/bridge/input.zig`: `the Continue form and its answers`, `URL rounds: the elicitationId, the Continue form and the complete notification`. `bridges/vscode/test/input_test.zig`: `a URL that the user accepted and that a later round asks for again gets the Continue form`. | Done (M2) |
| The bridge drops a late response to a `b-` request and writes nothing to standard output. VS Code ignores a cancel for the requests that it received, so late responses are normal. | `src/bridge/Frontend.zig`, `src/bridge/input.zig` | `src/bridge/Frontend.zig`: `the client cancels the original request while a request of the bridge waits`, `answers of the client without a request, and an answer that is not valid`. `bridges/vscode/test/input_test.zig`: `answers with an unknown, numeric or null id get nothing, and a bad answer line resolves its request`. `bridges/vscode/test/negative_test.zig`: `responses of VS Code that belong to no request get no answer`. | Done (M2) |
| A slot removes its pending entries before it sends `notifications/cancelled`, so a late answer never reaches freed memory | `src/bridge/Frontend.zig` | `src/bridge/Frontend.zig`: `the client cancels the original request while a request of the bridge waits`, `the bridge cancels only the requests to the client that went out`. The tests use the testing allocator, which finds leaks. | Done (M2) |

## Client obligations

The specification gives some obligations to the client. VS Code does some of them. The bridge does the checks that VS Code does not do, before a message goes to VS Code.

| Obligation | Done by | Detail |
| --- | --- | --- |
| Consent before the client opens the URL of a URL elicitation<sup>[9](#ref-9)</sup> | VS Code | VS Code asks the user. Then it opens the URL with `openerService.open` and `allowCommands: false`<sup>[10](#ref-10)</sup>. |
| Display of the full URL of a URL elicitation | VS Code | VS Code shows the full URL before the user accepts. |
| Only safe URL schemes in a URL elicitation | The bridge (M2) | The opener of VS Code also opens `vscode:` handlers and `file:` URIs, so the bridge refuses them first. |
| Consent before each sampling request<sup>[11](#ref-11)</sup> | VS Code | VS Code asks the user before the model gets the request. |
| The tool rules of sampling messages | The bridge (M2) | VS Code ignores `tools` and `includeContext`. |
| A form answer that matches `requestedSchema` | The bridge (M2) | VS Code changes the type of form values without a check against the schema. |
| Roots with `file://` only | The bridge (M2) | The bridge drops each other root. |
| The response to `includeContext` | No party | The client can ignore it, and VS Code ignores it. |

## Notification threats

Revision 2026-07-28 sends the list changes and the resource updates on a `subscriptions/listen` stream<sup>[12](#ref-12)</sup>. The bridge keeps one such stream open for VS Code, and it sends the events as the notifications of revision 2025-11-25. A `notifications/cancelled` names a request by its id<sup>[13](#ref-13)</sup>. The upstream requests of the bridge and the requests of VS Code both have ids from 1. Thus a cancellation from the upstream server can name a request of VS Code.

| Requirement | Module | Test | State |
| --- | --- | --- | --- |
| A `notifications/cancelled` of the upstream server never reaches VS Code, also when it ends a listen stream. VS Code would cancel its own request with the same id. | `src/bridge/notify.zig`, `src/bridge/translate.zig` | `bridges/vscode/test/notify_test.zig`: `an upstream notifications/cancelled that ends the listen stream never reaches VS Code`. That test has three cases: the result before the cancellation, the cancellation before the result, and the cancellation without a result. `test/process_test.zig`: `the upstream server ends its listen stream at its shutdown: VS Code gets no notifications/cancelled, and the bridge exits with code 1`. | Done (M3) |
| Only `notifications/tools/list_changed`, `notifications/prompts/list_changed`, `notifications/resources/list_changed` and `notifications/resources/updated` of a listen stream reach VS Code. The bridge removes the subscription id from their `_meta`. The bridge reads each acknowledgment, but VS Code does not get it. | `src/bridge/notify.zig`, `src/bridge/translate.zig` | `src/bridge/notify.zig`: `only the four events go to the client, without the subscription id`. `src/bridge/translate.zig`: `listen events: the allowlist, the subscription id and the acknowledgment`. | Done (M3) |
| An event of a replaced stream never comes after the response of the `resources/subscribe` or `resources/unsubscribe` that replaced the stream. The acknowledgment of the new stream writes the response. Only the active stream writes events, and an older stream never becomes active again. | `src/bridge/notify.zig` | `src/bridge/notify.zig`: `the response of a change comes before the first event of the new stream, and the old stream ends after the acknowledgment`, `an older stream that sends its first acknowledgment after the stream of a change stays inactive`. `bridges/vscode/test/notify_test.zig`: `the last resources/unsubscribe: an update of the old stream after its cancellation does not reach VS Code`. | Done (M3) |
| Only `traceparent`, `tracestate` and the `vscode.*` keys of the `_meta` of VS Code go upstream. The bridge also removes a key that `validateKey` refuses, a key of zig-sdk and a key with a reserved prefix. Thus one bad key cannot make a request fail. | `src/bridge/translate.zig`, `bridges/vscode/vscode.zig` | `src/bridge/translate.zig`: `forward params keep the _meta keys that the profile allows, and only valid keys`. `bridges/vscode/vscode.zig`: `the VS Code profile passes the trace keys and the vscode keys`. `bridges/vscode/test/notify_test.zig`: `_meta: the trace context and the vscode keys reach the upstream server, and the other keys stay with the bridge`. | Done (M3) |

## Sign-in threats

zig-sdk never opens an authorization URL. It gives the URL to the application. In milestone M4 the bridge is that application, so the bridge must open the URL safely. An upstream server controls the start of the URL, and a command injection through that URL is a known attack on `mcp-remote`: CVE-2025-6514, `GHSA-6xpm-ggf7-wc3p`<sup>[14](#ref-14)</sup>.

| Requirement | Module | Planned test | State |
| --- | --- | --- | --- |
| The bridge opens the browser without a shell. On Windows it calls `ShellExecuteW`, and never `cmd.exe`, `start`, PowerShell, `rundll32` or `explorer`. On other systems it runs `$BROWSER`, `open` or `xdg-open` with the URL as the only argument. | `src/bridge/oauth.zig` | A fake opener records exactly one argument: the URL | Planned (M4) |
| The opener process cannot use the standard input or output of the bridge, so a text browser cannot read or write the MCP pipe | `src/bridge/oauth.zig` | The opener process has its standard input and output closed | Planned (M4) |
| Before it opens a URL, the bridge validates it. The URL has `https` (with `http` only to a loopback host in tests), a host and no user information. | `src/bridge/oauth.zig` | The schemes `file:`, `ms-settings:` and `javascript:`, and user information, give an error | Planned (M4) |
| The URL has only the bytes `0x21` to `0x7E`, and at most 8 KiB. It has none of the double quote, `<`, `>`, `\`, `^`, the backtick, `{`, the vertical bar and `}`. A `%` must start a valid `%XX`. | `src/bridge/oauth.zig` | A URL with `&calc&`, `^`, the vertical bar, a bad `%`, CR, LF, a space or too many bytes gives an error. A real URL with many fields passes. | Planned (M4) |
| The bridge never opens or prints a URL that the validator refuses. It prints a valid URL once to standard error, with a fixed prefix. | `src/bridge/oauth.zig` | The refused text never occurs on standard error | Planned (M4) |
| The bridge opens the browser directly only before `notifications/initialized`. A later challenge goes to VS Code as a URL elicitation, one flow at a time, with a cooldown and one step-up attempt. | `src/bridge/oauth.zig` | A 403 `insufficient_scope` during `tools/call` gives a URL elicitation. Accept gives a retry that succeeds, and decline gives -32603. | Planned (M4) |
| Without `elicitation.url` from VS Code, a later challenge gives -32603, and no browser opens | `src/bridge/oauth.zig` | A challenge after the start without `elicitation.url` | Planned (M4) |
| The loopback receiver listens only on `127.0.0.1`, never on `localhost` or `[::1]`, at a fixed port without `reuse_address`. It listens before the browser opens. If the port is in use, the sign-in fails at once. | `src/bridge/oauth.zig` | A port in use gives an `initialize` error that names `--redirect-port` | Planned (M4) |
| The receiver accepts one redirect only: a `GET` of the callback path with the expected `state`. Other requests get 404 or 400, and the receiver continues to wait. zig-sdk then checks `state` again, and it also checks `iss`. | `src/bridge/oauth.zig` | A wrong `state`, then the correct `state`. A favicon request, a POST and an idle connection. | Planned (M4) |
| The receiver has a head limit of 16 KiB and a head time limit of 10 s, and it reads no body. Each connection closes after one response, and the page echoes nothing from the request. | `src/bridge/oauth.zig` | An oversized head and a slow head | Planned (M4) |
| The wait for the redirect has a deadline of 5 min. A cancel from VS Code, the deadline or the end of input stops the wait. The accept loop uses the wake pattern of zig-sdk, so Windows never loses a cancel. | `src/bridge/oauth.zig` | The deadline gives its -32603 message. The end of input during the wait gives an exit in less than 10 s. | Planned (M4) |
| The bridge has its own OAuth identity: the `client_name` `mcp-bridge-vscode (zig-bridge-sdk)`, its own keychain service and its own storage identity. A consent screen never shows the name of VS Code. | `src/bridge/oauth.zig` | A unit test of the registration body, the keychain service and the storage identity | Planned (M4) |
| Only a reviewed change can alter the client ID metadata document `site/vscode/client.json`. `CODEOWNERS` and rulesets protect it. | `site/vscode/client.json` | Design: the rules of the repository | Planned (M4) |

## Token storage threats

| Requirement | Module | Planned test | State |
| --- | --- | --- | --- |
| The bridge tries the keychain of the host first. On a system without a display, the bridge disables the prompts of the keychain. It never waits for a prompt without a deadline. | `src/bridge/oauth.zig` | A locked collection with prompts off gives the file store, and the record is still there at the next start | Planned (M4) |
| When the keychain gives `KeychainLocked` or `KeychainUnavailable` at a load or a save, the bridge uses the fallback until the process stops. It logs this once. | `src/bridge/oauth.zig` | `KeychainUnavailable` with a key and without a key | Planned (M4) |
| The file store needs a 32-byte key from outside the token directory: `MCP_BRIDGE_TOKEN_KEY` with 64 hex digits, or a private `--token-key-file`. The bridge never writes the key next to the tokens and has no built-in key. | `src/bridge/oauth.zig` | A bad key length, and a key file that is not private | Planned (M4) |
| Without a keychain and without a key, the bridge keeps the tokens in memory, and each start needs a new sign-in | `src/bridge/oauth.zig` | The store choice without a keychain and without a key | Planned (M4) |
| An explicit `--token-store` choice that fails gives an error and no silent fallback. At the start, one line on standard error names the active store. | `bridges/vscode/main.zig`, `src/bridge/oauth.zig` | An explicit store that is not available | Planned (M4) |

## Limits

The bridge has limits, so that a slow, broken or hostile server cannot use resources without end. Some time limits are high on purpose. A user can take a long time to answer a prompt, and the cancel of VS Code stops the request earlier. No time limit is infinite. The values of M1 to M3 are the defaults on `main`, and the values of M4 are a plan.

| Limit | Value | Milestone |
| --- | --- | --- |
| Time limit of the list requests and `completion/complete` | 120 s (`Timeouts.list`) | M1 |
| Time limit of the first round of `resources/read` and `prompts/get` | 120 s (`Timeouts.read`) | M1 |
| Time limit of each round of `tools/call` | 1 h (`Timeouts.call`). The cancel of VS Code is the outer limit. | M1 |
| Time limit of `server/discover` on stdio | 60 s, set with `--discover-timeout` | M1 |
| Size of a line on stdio, from VS Code and from the upstream server | 64 MiB, set with `--max-line-bytes` | M1 |
| Nesting depth of a line from VS Code | 64 levels (`json_max_depth` of zig-sdk) | M1 |
| Progress notifications | 50 per second for each upstream request (`max_progress_rate_per_s` of zig-sdk) | M1 |
| Requests in flight | 256 (`max_in_flight_requests` of zig-sdk). A request over the limit gets -32603 at once. | M1 |
| Stop at the end of input | One `shutdown_grace` (2 s) for the requests in flight. A watchdog stops the bridge 8 s after the end of stdin. | M1 |
| Wait for the answers of VS Code to the input requests of one round | 1 h (`Timeouts.input`). This limit also applies to each later round of `resources/read` and `prompts/get`. | M2 |
| Rounds of one request | 10 (`mrtr_max_rounds_client` of zig-sdk) | M2 |
| Input requests in one round | 16 (`max_input_requests_per_round`) | M2 |
| Wait before a new listen stream after a loss | 0.5 s at first, two times longer after each loss, at most 30 s. A stream that lives for 10 s after its acknowledgment resets the wait. | M3 |
| Size of an upstream response on HTTP | 64 MiB, set with `--max-response-bytes` | M4 (planned) |
| Wait for the sign-in redirect | 5 min | M4 (planned) |
| Request head at the loopback receiver | 16 KiB and 10 s | M4 (planned) |
| Authorization URL | 8 KiB | M4 (planned) |

## Not covered yet

- The rows of milestone M4 name planned tests, and the repository does not have these tests yet.
- No test examines the log for the command line. The planned marker test of M4 also covers the command line.
- No test starts VS Code itself. The transcript tests and the process tests send the requests of VS Code 1.140 as fixed text. The CI job `interop` uses a client of the TypeScript SDK.
- The order of events relative to responses applies to a stdio upstream. For the HTTP upstream of M4, the plan gives no guarantee of this order.
- In the plan of M4, other upstream requests wait for the lock of `OAuthClient` during a sign-in, and a cancel cannot stop them. Only the deadline of 5 min limits this wait.
- The planned file token store of M4 protects the tokens against other accounts and against a copy of the token directory alone. It does not protect them against code that runs as the same user.
- After M4, on remote hosts, in WSL, in Dev Containers and in Codespaces, the tokens stay on the remote side. A rebuild of a Dev Container deletes them, unless the token directory is on a mounted volume.

The [Roadmap](Roadmap) gives the milestone of each part.

## References

1. <a name="ref-1"></a> [MCP-SECURITY-BP-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-security-bp-2026-07-28): Security best practices.
2. <a name="ref-2"></a> [zig-sdk Threat Model](https://github.com/ChristianPresley/zig-sdk/wiki/Threat-Model): The security requirements of zig-sdk.
3. <a name="ref-3"></a> [MCP-STDIO-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-stdio-2026-07-28): The stdio transport 2026-07-28.
4. <a name="ref-4"></a> [MCP-AUTH-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-auth-2026-07-28): Authorization overview 2026-07-28.
5. <a name="ref-5"></a> [RFC8252](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#rfc8252): OAuth 2.0 for Native Apps.
6. <a name="ref-6"></a> [VS Code issue 339276](https://github.com/microsoft/vscode/issues/339276): An array parameter without `items` blocks the tools of a server.
7. <a name="ref-7"></a> [MCP-MRTR-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-mrtr-2026-07-28): Multi round-trip requests 2026-07-28.
8. <a name="ref-8"></a> [MCP-ROOTS-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-roots-2026-07-28): Roots 2026-07-28.
9. <a name="ref-9"></a> [MCP-ELICITATION-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-elicitation-2026-07-28): Elicitation 2026-07-28.
10. <a name="ref-10"></a> [VS Code MCP source](https://github.com/microsoft/vscode/tree/main/src/vs/workbench/contrib/mcp): The MCP client of VS Code.
11. <a name="ref-11"></a> [MCP-SAMPLING-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-sampling-2026-07-28): Sampling 2026-07-28.
12. <a name="ref-12"></a> [MCP-SUBSCRIPTIONS-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-subscriptions-2026-07-28): Subscriptions 2026-07-28.
13. <a name="ref-13"></a> [MCP-CANCELLATION-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-cancellation-2026-07-28): Cancellation and timeouts 2026-07-28.
14. <a name="ref-14"></a> [`GHSA-6xpm-ggf7-wc3p`](https://github.com/advisories/GHSA-6xpm-ggf7-wc3p): CVE-2025-6514, command injection in `mcp-remote`.
