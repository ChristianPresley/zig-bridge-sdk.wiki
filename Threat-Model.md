# Threat Model

<!-- ste: descriptive | reviewed: 2026-10-06 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.3.0 bridge-sdk=0.0.0 -->

This page maps the security requirements of the bridges to their modules and tests. It uses the security guidance of the specification<sup>[1](#ref-1)</sup>. The threat model of zig-sdk covers the SDK itself<sup>[2](#ref-2)</sup>. At milestone M0 the bridge has no runtime, so each row is a plan and names the milestone that adds it. The repository file `SECURITY.md` tells you how to report a vulnerability.

**Applies to:** zig-bridge-sdk at milestone M0 and the `vscode` bridge. Each row applies from the milestone that it names.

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

## Planned defaults

| Setting | Default | Why | Milestone |
| --- | --- | --- | --- |
| Standard output | JSON-RPC lines only. Logs go to standard error. | Other text on standard output breaks the stdio connection<sup>[3](#ref-3)</sup>. | M1 |
| Logs | No header values, no tokens, no loopback query and no command line. Frame bodies only when the user enables them, truncated and masked. | VS Code shows standard error in its Output channel. | M1 |
| Error messages | A fixed text, a code and `data.cause`. Never the standard error text of the child and never a secret. | The model in VS Code also gets the error message. | M1 |
| Secrets on the command line | None. Header secrets come from `--header-env`, and the client secret comes from `MCP_BRIDGE_CLIENT_SECRET`. | VS Code logs the command line, and the process list shows it. A stdio server gets its credentials from the environment<sup>[4](#ref-4)</sup>. | M4 |
| Upstream URL | `https`, or `http` to a loopback host only. | Tokens never cross the network as plain text. | M4 |
| Insecure options | None in the shipped executable: no `--allow-http`, no `--insecure` and no `--headless`, also not through an environment variable. | A configuration cannot disable the checks of TLS or of the redirect. | M4 |
| Browser | The bridge opens it directly only for the first sign-in, before `notifications/initialized`. | For each later sign-in, VS Code asks the user for consent first. | M4 |
| Redirect URI | `http://127.0.0.1:<port>/callback` at a fixed port. | A loopback redirect stays on the host<sup>[5](#ref-5)</sup>. | M4 |
| Token store | The keychain of the host, then an encrypted file with a key from outside its directory, then memory. | A token never goes to disk without encryption. | M4 |

## Process and command line threats

| Requirement | Module | Planned test | State |
| --- | --- | --- | --- |
| Only JSON-RPC lines go to standard output, and the bridge exits at the end of its input | `bridges/vscode/main.zig`, `src/bridge/Frontend.zig` | Close the input in each state, and check the exit in `2 × shutdown_grace + 2 s` | Planned (M1) |
| The bridge never logs header values, tokens, the loopback query or the command line | `bridges/vscode/main.zig`, `src/bridge/Upstream.zig` | A marker value in each secret never occurs in the log | Planned (M1) |
| An error message has a fixed text, and no output of the child and no secret | `src/bridge/translate.zig` | Transcripts check the code, the message and `data.cause` of each error | Planned (M1) |
| A secret header value comes from the environment through `--header-env Name=VAR`, and error messages name only the header | `bridges/vscode/main.zig` | A missing environment variable | Planned (M4) |
| The client secret comes only from `MCP_BRIDGE_CLIENT_SECRET`, never from the command line | `bridges/vscode/main.zig`, `src/bridge/oauth.zig` | Sign-in with `--client-id` and the secret from the environment, at an authorization server without dynamic registration | Planned (M4) |
| The bridge refuses the reserved header names `host`, `connection`, `content-length`, `transfer-encoding`, `accept`, `content-type`, `accept-encoding`, `dpop` and `mcp-*` | `bridges/vscode/main.zig` | Each reserved name gives an error | Planned (M4) |
| A static `Authorization` header and OAuth cannot occur together, so two `Authorization` headers never go out | `bridges/vscode/main.zig`, `src/bridge/Upstream.zig` | The bridge refuses the two together | Planned (M4) |
| An `http` upstream URL is valid only for a loopback host | `bridges/vscode/main.zig` | An `http` URL for a host that is not loopback gives an error | Planned (M4) |

## Upstream threats

| Requirement | Module | Planned test | State |
| --- | --- | --- | --- |
| When the upstream child process stops, each request in flight gets -32603 and the bridge exits with code 1 | `src/bridge/Upstream.zig`, `src/bridge/Frontend.zig` | A crash when idle, during a listen stream and during a call: -32603, exit code 1 and no partial frame | Planned (M1) |
| Every upstream request has a finite time limit, so a frame that the zig-sdk client drops cannot block a request without end | `src/bridge/Upstream.zig` | A scripted upstream drops one response, and the bridge answers -32603 in the limit of the method | Planned (M1) |
| An upstream that never answers `server/discover` gives an `initialize` error, and the bridge stays alive | `src/bridge/Frontend.zig` | An upstream that never answers `server/discover` | Planned (M1) |
| The reader never blocks. Over the limit of requests in flight, a new request gets -32603 at once. | `src/bridge/Frontend.zig` | With a limit of 1, a second request gets -32603 at once | Planned (M1) |
| A bad line gets an error with the id from a bounded head of the line | `src/bridge/Frontend.zig` | Malformed, oversized, invalid UTF-8 and lone surrogate lines | Planned (M1) |
| A request before `initialize` gets a fixed answer. A second `initialize` gets -32600, and the bridge never builds the client again. | `src/bridge/Frontend.zig` | Requests before `initialize`, and two `initialize` requests | Planned (M1) |
| A `notifications/cancelled` from the upstream server never reaches VS Code | `src/bridge/Upstream.zig` | No cancel reaches VS Code when the upstream server stops | Planned (M1) |
| The bridge removes a `nextCursor` that is not a string. VS Code asks for the next page while `nextCursor` has a value, so a `null` value makes it loop. | `src/bridge/translate.zig` | No `nextCursor: null` in a result to VS Code | Planned (M1) |
| An array schema without `items` gets `items: {}`. One such schema can make VS Code drop every tool of the server or fail each chat request<sup>[6](#ref-6)</sup>. | `src/bridge/translate.zig` | Unit tests of the schema walker, and a draft-07 check of each `inputSchema` | Planned (M1) |
| An upstream error -32042 does not go to VS Code without a change, because VS Code opens each URL in its `data.elicitations` | `src/bridge/translate.zig` | The error -32042 gives -32603 without data, or each URL gets the URL check | Planned (M2) |
| For an HTTP upstream, the bridge removes `http:`, `https:` and `file:` icons. A `file:` icon of a remote server must not get the trust of a local process. | `src/bridge/translate.zig` | No `file:` or `http:` or `https:` icon reaches VS Code | Planned (M4) |

## Input request threats

With `allow_input_required`, the zig-sdk client gives the input requests to the bridge before `answerInput` runs<sup>[7](#ref-7)</sup>. So the bridge must do the checks of `answerInput` itself, before anything goes to VS Code. If a check fails, the bridge sends nothing of that round to VS Code. The original request then gets -32603 with a message that names the key of the input request.

| Requirement | Module | Planned test | State |
| --- | --- | --- | --- |
| An input request uses only a mode or a capability that VS Code declared: the elicitation mode, `sampling` or `roots` | `src/bridge/input.zig` | An input request for a capability that VS Code did not declare | Planned (M2) |
| A URL elicitation has a valid absolute URL with `https`, or `http` to a loopback host. For another scheme, such as `file:`, `vscode:`, `command:`, `javascript:` or `data:`, the bridge sends the action `decline` to the server and logs a warning. | `src/bridge/input.zig` | A `file:` URL gives `decline` to the server and no `elicitation/create` to VS Code | Planned (M2) |
| A sampling request with `tools` or `toolChoice` fails, because VS Code declares no `sampling.tools`. The messages must pass `checkSamplingMessages`. | `src/bridge/input.zig` | Sampling with tools gives -32603, and nothing reaches VS Code | Planned (M2) |
| An answer has `content` only for accept, and never for the accept of a URL elicitation. Accepted form content must match `requestedSchema`. | `src/bridge/input.zig` | Form content that does not match the schema | Planned (M2) |
| Only `file://` roots go to the server<sup>[8](#ref-8)</sup> | `src/bridge/input.zig` | A root that is not `file://` | Planned (M2) |
| A round has at most 16 input requests (`max_input_requests_per_round`) | `src/bridge/input.zig` | A round with 17 input requests gives -32603, and nothing reaches VS Code | Planned (M2) |
| A request has at most `mrtr_max_rounds_client` rounds | `src/bridge/input.zig` | The error for too many rounds | Planned (M2) |
| A URL that the user accepted does not open again. If a later round asks for it again, VS Code gets one form elicitation with "Continue". | `src/bridge/input.zig` | A tool that returns the same URL request two times | Planned (M2) |
| The bridge drops a late response to a `b-` request and writes nothing to standard output. VS Code ignores a cancel for the requests that it received, so late responses are normal. | `src/bridge/Frontend.zig`, `src/bridge/input.zig` | A cancel, then a late answer, then `ping` | Planned (M2) |
| A slot removes its pending entries before it sends `notifications/cancelled`, so a late answer never reaches freed memory | `src/bridge/Frontend.zig` | No leaks under the testing allocator | Planned (M2) |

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

## Sign-in threats

zig-sdk never opens an authorization URL. It gives the URL to the application. In milestone M4 the bridge is that application, so the bridge must open the URL safely. An upstream server controls the start of the URL, and a command injection through that URL is a known attack on `mcp-remote`: CVE-2025-6514, `GHSA-6xpm-ggf7-wc3p`<sup>[12](#ref-12)</sup>.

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

The bridge has limits, so that a slow, broken or hostile server cannot use resources without end. Some time limits are high on purpose. A user can take a long time to answer a prompt, and the cancel of VS Code stops the request earlier. No time limit is infinite.

| Limit | Planned value | Milestone |
| --- | --- | --- |
| Time limit of the list requests and `completion/complete` | 60 s to 120 s | M1 |
| Time limit of the first round of `resources/read` and `prompts/get` | 120 s | M1 |
| Time limit of `tools/call` and of each retry round with input responses | About 1 h. The cancel of VS Code is the outer limit. | M1 |
| Time limit of `server/discover` on stdio | 60 s, set with `--discover-timeout` | M1 |
| Size of an upstream line on stdio | 64 MiB | M1 |
| Size of an upstream response on HTTP | 64 MiB, set with `--max-response-bytes` | M4 |
| Progress notifications | 50 per second for each request | M1 |
| Requests in flight | A fixed limit. A request over the limit gets -32603 at once. | M1 |
| Stop at the end of input | One `shutdown_grace` for the requests in flight, then a watchdog of about 8 s | M1 |
| Rounds of one request | `mrtr_max_rounds_client` | M2 |
| Input requests in one round | 16 | M2 |
| Wait for the sign-in redirect | 5 min | M4 |
| Request head at the loopback receiver | 16 KiB and 10 s | M4 |
| Authorization URL | 8 KiB | M4 |

## Not covered yet

- Milestone M0 has no runtime. Each row of this page names a planned test, and the repository does not have that test yet.
- During a sign-in, other upstream requests wait for the lock of `OAuthClient`, and a cancel cannot stop them. Only the deadline of 5 min limits this wait.
- The file token store protects the tokens against other accounts and against a copy of the token directory alone. It does not protect them against code that runs as the same user.
- On remote hosts, in WSL, in Dev Containers and in Codespaces, the tokens stay on the remote side. A rebuild of a Dev Container deletes them, unless the token directory is on a mounted volume.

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
12. <a name="ref-12"></a> [`GHSA-6xpm-ggf7-wc3p`](https://github.com/advisories/GHSA-6xpm-ggf7-wc3p): CVE-2025-6514, command injection in `mcp-remote`.
