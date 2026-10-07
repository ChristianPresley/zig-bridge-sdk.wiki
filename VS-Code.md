# MCP bridge for Visual Studio Code

<!-- ste: descriptive | reviewed: 2026-10-07 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.4.0-stack@cda66dc bridge-sdk=0.0.0@af8a15d vscode=1.140.0 -->

This page describes the contract between Visual Studio Code (VS Code) and the `vscode` bridge. VS Code 1.140 has two MCP clients, and both can speak revision 2025-11-25<sup>[1](#ref-1)</sup>. The executable `mcp-bridge-vscode` is a stdio server for these clients, and it speaks revision 2026-07-28<sup>[2](#ref-2)</sup> to the upstream server. For each requirement of VS Code, the page tells what the bridge does and which milestone added it. It also gives the configuration of VS Code and the steps to find the cause of a problem. The [Translation Rules](Translation-Rules) page gives the rule for each message.

**Applies to:** zig-bridge-sdk on `main` at commit `af8a15d`, with the milestones M0 to M3. The `vscode` bridge, VS Code 1.140.0, and zig-sdk at commit `cda66dc` before its release 0.4.0. The rows for M4 and M5 are plans.

## The two MCP clients of VS Code

VS Code 1.140.0 has two MCP clients. Both get the same launch configuration from `mcp.json`.

| Client | Protocol | Notes |
| --- | --- | --- |
| Local harness (the workbench client) | Revision 2025-11-25 only. It starts each connection with `initialize`, and it has no fallback to a later revision. | It operates the MCP user interface of VS Code: the server list, the prompts, the resources, the `mcp-resource:` editors and the Output channel. A zig-sdk server on stdio answers its `initialize` with -32601. This client is the primary target of the bridge. |
| Copilot harness (the Agent Host, Copilot runtime 1.0.89-7) | It sends `server/discover` first. After the error -32601, it sends `initialize` of revision 2025-11-25<sup>[3](#ref-3)</sup>. It also sends `initialize` after a time limit, or after a discover result that it cannot use<sup>[4](#ref-4)</sup>. | It has no support for multi round-trip requests (MRTR)<sup>[5](#ref-5)</sup>. Thus it can list and call the tools of a zig-sdk server, but a tool that asks for input cannot complete. |

The setting `chat.defaultToCopilotHarness` is false by default, and VS Code enables the Copilot harness by experiment. VS Code marks the Local harness as "will be removed in a future release". The issue for revision 2026-07-28 in VS Code is open, with the label `agent-host-mitigated`<sup>[6](#ref-6)</sup>.

## Requirements of VS Code (R1 to R8)

The Local harness needs these properties of a server<sup>[7](#ref-7)</sup>. The last column names the milestone that added the behavior of the bridge.

| Item | What VS Code needs | What the bridge does | Milestone |
| --- | --- | --- | --- |
| R1 | `initialize` gets a result with a `capabilities` object, and `serverInfo` with `name` and `version`. Without `capabilities.tools`, VS Code never sends `tools/list`. VS Code ignores the `protocolVersion` of the result. | The bridge makes the result from the `server/discover` result of the upstream server. Without server information from the upstream server, `serverInfo` has the value of `--name` and the version of the bridge. The default name is the file name of the upstream command without its extension. VS Code makes the ids of the tools and the keys of the tool approvals from this name. | M1 |
| R2 | VS Code sends `notifications/initialized`. `logging/setLevel` can come before it. | The bridge answers `ping` and `logging/setLevel` itself in each state. `notifications/initialized` opens the listen stream when the `initialize` result declares a list change or `resources.subscribe`. | M1, M3 |
| R3 | The requests have no `_meta` keys for the protocol version or the capabilities. The `_meta` of `tools/call` has only `progressToken` (a unique string), `vscode.conversationId`, `vscode.requestId`, `traceparent` and `tracestate`. A list request has `{}` and an optional `cursor`. | The client of zig-sdk adds the `_meta` keys of revision 2026-07-28 to each upstream request. The progress token stays with the bridge. From M3, `traceparent`, `tracestate` and the `vscode.` keys go to the upstream server. | M1, M3 |
| R4 | No `nextCursor: null`. VS Code asks for the next page while the result has `nextCursor`, also when its value is null. | A list result loses each `nextCursor` that is not a string. | M1 |
| R5 | A `tools/call` result has a `content` array. | The bridge adds an empty `content` array when the upstream result has none. | M1 |
| R6 | VS Code examines the tool schemas two times. (a) The workbench checks each `inputSchema` against JSON Schema draft-07. It omits each tool that fails, and it shows a Warning notification. (b) The Copilot extension stops each chat request when a schema has `type: "array"` and an `items` value that is false in JavaScript<sup>[8](#ref-8)</sup>. One such schema stops the requests for all tools of all servers. | For check (b), the bridge gives `items: {}` to each such array schema of a tool `inputSchema`. It writes one log line with the JSON pointer of the schema. It also removes each `outputSchema` whose root does not have `type: "object"`. The bridge does not do check (a). | M1 |
| R7 | Stdout has only JSON-RPC lines, and the logs go to stderr<sup>[9](#ref-9)</sup>. The server exits soon after the end of stdin. | The bridge writes only JSON-RPC messages to stdout and each log line to stderr. At the end of stdin, it stops in a bounded time. The section [The stop sequence of VS Code](#the-stop-sequence-of-vs-code) gives the steps. | M1 |
| R8 | VS Code never gets the `input_required` result of revision 2026-07-28<sup>[10](#ref-10)</sup>. | The bridge does the rounds of each `InputRequiredResult` itself. VS Code gets only a complete result or an error. | M2 |

## The Copilot harness (C1 to C4)

| Item | What the harness does | What the bridge does | Milestone |
| --- | --- | --- | --- |
| C1 | Its first frame can be `server/discover`<sup>[11](#ref-11)</sup>, before `initialize`. | The bridge answers `server/discover` with -32601 at once, in each state, and never sends it to the upstream server. Before the `initialize` result, a request with the `_meta` key `io.modelcontextprotocol/protocolVersion` also gets -32601. Then the bridge accepts the `initialize` that comes next. | M1 |
| C2 | Its `initialize` comes from `copilot-cli` with revision 2025-11-25. It declares `sampling` and `elicitation` with `form` and `url`, but no `roots`. | The bridge declares the same input kinds to the upstream server. A roots input request then fails with -32603. | M1, M2 |
| C3 | Each request has `_meta.progressToken: 0`. | The integer 0 is a valid progress token. The bridge keys the progress by request, and never by token. | M1 |
| C4 | A late answer to `server/discover` can come before an `initialize` on the same connection. | The bridge answers `server/discover` at once, without the upstream server. Thus no late answer occurs. | M1 |

## Features that VS Code uses (O1 to O11)

VS Code uses these features when the server declares them.

| Item | What VS Code does | What the bridge does | Milestone |
| --- | --- | --- | --- |
| O1 | `elicitation/create` in form mode and in URL mode<sup>[12](#ref-12)</sup>. A URL elicitation needs an `elicitationId`, and VS Code reads `notifications/elicitation/complete`. | The bridge sends each elicitation of the upstream server to VS Code. A URL elicitation gets an `elicitationId`, and VS Code gets `notifications/elicitation/complete` after the step. | M2 |
| O2 | `sampling/createMessage`, with the consent of the user, and only text, image and audio content. VS Code ignores `tools` and `includeContext`. A refusal of the user gives the error -32000. | The bridge refuses a sampling request with `tools`, `toolChoice` or a tool content block, because VS Code declares no `sampling.tools`. It does not examine `includeContext`. The error of VS Code goes to the original request. | M2 |
| O3 | `roots/list` gives the folders of the workspace as `file://` URIs. | The upstream server gets only the roots with a `file://` URI. | M2 |
| O4 | Progress with the token of VS Code. | The progress of all rounds goes to VS Code with the token of VS Code. Without a token, the bridge drops the progress. | M1 |
| O5 | `logging/setLevel` and `notifications/message`. | The bridge sends the level with each upstream request. VS Code gets each log message of the upstream server at that level or above. | M3 |
| O6 | `notifications/tools/list_changed` and `notifications/prompts/list_changed`. VS Code then lists the tools or the prompts again. | A listen stream<sup>[13](#ref-13)</sup> gets the list changes of the upstream server, and the bridge sends them to VS Code. `notifications/resources/list_changed` also goes to VS Code. | M3 |
| O7 | `resources/subscribe` and `notifications/resources/updated`. VS Code never sends `resources/unsubscribe`. | The bridge adds the URI to the listen stream, and it sends each update of the resource to VS Code. It also accepts `resources/unsubscribe`. | M3 |
| O8 | VS Code sends `completion/complete` also when the server does not declare `completions`. | The bridge always forwards `completion/complete`. An upstream error, for example -32601, goes to VS Code without a change. | M1 |
| O9 | Prompts and resources. | The bridge forwards `prompts/list`, `prompts/get`, `resources/list`, `resources/templates/list` and `resources/read`. From M2, `prompts/get` and `resources/read` can ask for input. | M1, M2 |
| O10 | `instructions`, `title` and the annotations. An icon with a `data:` URI always shows. VS Code drops the `http:` and `https:` icons of a stdio server, and it gives `file:` icons the trust of a local process. | The `initialize` result keeps `instructions`, and the `title`, `icons`, `description` and `websiteUrl` of the server information. The results keep the annotations and the icons. For an HTTPS upstream, M4 removes the `file:`, `http:` and `https:` icons. | M1, M4 (planned) |
| O11 | MCP Apps<sup>[14](#ref-14)</sup>: the extension `io.modelcontextprotocol/ui` and the `ui://` resources. | The extensions go to the two sides, except the Tasks extension. `structuredContent` stays as the upstream server sent it, because an app reads it. A `ui://` resource reaches VS Code with `resources/read`. | M1 |

Revision 2026-07-28 has no `ping` from the server to the client, and the bridge never sends one. The bridge answers each `ping` of VS Code with `{}`.

## Quirks of VS Code

| Quirk of VS Code | What the bridge does | Milestone |
| --- | --- | --- |
| When VS Code gets `notifications/cancelled`, it cancels its own request with that id. The ids of VS Code and of the upstream server are integers, thus they can be equal. | VS Code never gets a `notifications/cancelled` of the upstream server. The requests of the bridge to VS Code have string ids, such as `b-1`. | M1, M2 |
| VS Code ignores a `notifications/cancelled` for a request that it got. After a stop in the chat, a question of the bridge can stay open, and VS Code can answer late. An approved sampling request still runs the model. | The bridge sends the cancellation. Then it drops the late answer with only a debug line. | M2 |
| VS Code cannot show a form without a property, for example a confirmation. | VS Code gets a form with the message of the server and one choice, Continue. | M2 |
| VS Code does not examine the accepted content of a form against its schema. It also opens URLs with other schemes, such as `file:`, `vscode:` and `command:`. | The bridge examines the content before the upstream server gets it. It sends a URL to VS Code only with `https`, or with `http` and a loopback host. | M2 |
| VS Code opens each URL in the `data.elicitations` of the error -32042. | An upstream -32042 becomes -32603 without `data`. | M1 |
| After a tool call, VS Code lists the tools again before the next turn only when the list change comes before the result<sup>[15](#ref-15)</sup>. | On a stdio upstream, the bridge writes the events of the listen stream in the order of the upstream server, relative to the responses. | M3 |
| VS Code lists the tools and the prompts at the same time as `notifications/initialized`. A change before the first listen stream reaches no stream. | After the acknowledgment of the first stream, VS Code gets one list change for each declared list. | M3 |
| VS Code reads the updates of a resource only after the response to `resources/subscribe`. | The response `{}` goes out before the first update of the new listen stream. | M3 |
| VS Code 1.140 marks `.vscode/mcp.json` "Deprecated" in Add Server. It also reads `.mcp.json` and `$COPILOT_HOME/mcp-config.json`. | The examples on this page use `.vscode/mcp.json`, because only this file has password inputs for secrets. | M1 (documentation) |

## When the upstream server stops

The bridge never starts the upstream server again itself. When the upstream server stops and stdin is still open, the bridge writes an error line to stderr. It answers each request in flight with -32603 and the message of the cause `upstream_exited`. Then it exits with code 1. VS Code shows "Process exited with code 1", and it starts the bridge again at the next tool call.

## The stop sequence of VS Code

VS Code stops a stdio server in these steps<sup>[16](#ref-16)</sup>. The bridge stops itself before the first signal of VS Code.

| Time after the end of stdin | What VS Code does | What the bridge does |
| --- | --- | --- |
| 0 s | VS Code closes the stdin of the bridge. | The bridge starts its watchdog. It cancels each request in flight without a response, and it stops the listen stream. After at most `shutdown_grace` (2 s), it stops the upstream server and exits with code 0. |
| 8 s | Nothing. | If the bridge did not stop yet, the watchdog writes a warning line. On POSIX, it sends a kill signal to the process group of the upstream server. Then the bridge exits with code 0. |
| 10 s | On POSIX, VS Code sends a termination signal to each process of the tree. On Windows, VS Code does nothing at this time. | The bridge has no handler for the termination signal. |
| 20 s | VS Code stops the process tree by force. | Nothing. |

A second stop of VS Code stops the tree at once. The exit of the bridge cancels the kill that VS Code planned. When the extension host removes the handler, for example at a reload, VS Code clears its timers, and no kill follows. On Windows, the job object of libuv still stops the bridge. On POSIX, nothing stops it. Thus the bridge has its own watchdog.

To stop the upstream server, zig-sdk closes its stdin. A child process that does not exit in `shutdown_grace` gets a termination signal, and after one more `shutdown_grace` a kill signal. On POSIX, the signals go to the process group of the child process. On Windows, the job object of the child process stops the other processes of the job.

## Configuration

### The file `.vscode/mcp.json`

This file is the primary configuration of VS Code. Put the entry in `.vscode/mcp.json` of the workspace, or in the user configuration with **MCP: Open User Configuration**<sup>[17](#ref-17)</sup>:

```json
{
  "servers": {
    "demo": {
      "type": "stdio",
      "command": "/abs/path/mcp-bridge-vscode",
      "args": ["--", "/abs/path/your-server", "--its-args"]
    }
  }
}
```

The `--` separates the options of the bridge from the upstream command. The bridge starts that command and speaks revision 2026-07-28 to it over stdio. It does not examine the arguments after `--`. Write absolute paths. This file accepts the variables of VS Code, such as `${workspaceFolder}`. On Windows, write each backslash two times, for example `"C:\\tools\\mcp-bridge-vscode.exe"`.

### Secrets with inputs

VS Code writes the full command line to the Output channel at the Debug level, and the process list of the host also shows it. Thus never write a secret in `args`. Give the secret to the upstream server in an environment variable from a password input:

```json
{
  "inputs": [
    { "type": "promptString", "id": "api-key", "description": "API key", "password": true }
  ],
  "servers": {
    "demo": {
      "type": "stdio",
      "command": "/abs/path/mcp-bridge-vscode",
      "args": ["--", "/abs/path/your-server"],
      "env": { "API_KEY": "${input:api-key}" }
    }
  }
}
```

The upstream server gets the environment of the bridge. The bridge writes no environment values to its log. The Copilot harness does not get the entries of `.vscode/mcp.json` that use `${input:...}` or `${command:...}`.

### Other configuration files of VS Code 1.140

VS Code 1.140 also reads these files:

| File | Key of the servers | Variables |
| --- | --- | --- |
| `.mcp.json` in the root of the workspace | `mcpServers` | No `${...}` variables and no inputs. Write absolute paths. |
| `$COPILOT_HOME/mcp-config.json` | `mcpServers` | No `${input:...}` variables. |

```json
{
  "mcpServers": {
    "demo": {
      "type": "stdio",
      "command": "/abs/path/mcp-bridge-vscode",
      "args": ["--", "/abs/path/your-server", "--its-args"]
    }
  }
}
```

The `copilot` command line tool and the Copilot harness also read these files. Never write a secret in a `.mcp.json` file that you commit to a repository.

### Options of the bridge

```
mcp-bridge-vscode [options] -- <command> [args...]
```

| Option | What it does | Default |
| --- | --- | --- |
| `--name <name>` | The server name for VS Code when the upstream server sends no name. | The file name of `<command>` without its extension |
| `--log-level <level>` | The level of the log lines on stderr: `err`, `warn`, `info` or `debug`. | `info` |
| `--discover-timeout <s>` | The time in seconds for the answer of the upstream server to `server/discover`. | 60 |
| `--max-line-bytes <n>` | The maximum length of one message in bytes, from 1 to 1073741824 (1 GiB). The limit applies to the two sides. | 67108864 (64 MiB) |
| `--help` | Show the usage on stdout. | |
| `--version` | Show the version on stdout. | |

An option takes its value from the next argument or after an equals sign, for example `--name x` or `--name=x`. When an option occurs two times, the last value applies.

| Exit code | Cause |
| --- | --- |
| 0 | Stdin ended, and the bridge stopped. The watchdog also exits with code 0. |
| 1 | The upstream server stopped, or the bridge has an internal error. |
| 2 | The arguments are not valid. The bridge writes the cause and the usage to stderr. |

### Remote windows

A remote window of VS Code connects to a host over Secure Shell, to WSL or to a dev container. In such a window, a server of the workspace configuration or of the remote user configuration runs on the remote host. A server of the local user configuration runs on the local computer. For a server on the remote host, put the bridge and the upstream server on that host. VS Code for the Web cannot start stdio servers, thus the bridge does not operate there.

### Planned forms

- M4 (planned): `mcp-bridge-vscode <https-url>` connects to an upstream server over HTTPS, with OAuth sign-in. The secret values of the headers come from environment variables, not from `args`.
- M5 (planned): an API puts the bridge into a zig-sdk server. Then one executable serves the two revisions, without the separate bridge process.

The [Roadmap](Roadmap) gives the details of these milestones.

## The harness that each milestone serves

| Milestone | Local harness | Copilot harness |
| --- | --- | --- |
| M1 | The bridge forwards the requests for tools, prompts, resources and completion. The harness lists and calls the tools. | The harness gets -32601 for `server/discover`, and then it sends `initialize`. It lists and calls the tools. |
| M2 | The tools, the prompts and the resources that ask for input complete. | The tools that ask for input complete, although the harness has no support for MRTR. The harness declares no roots, thus a roots input request fails. |
| M3 | After a call that changes the tools, the harness lists the tools again before the next turn of the same chat request. An editor of a resource shows the changes of the resource. | The bridge sends the same notifications. The project has no manual check of them with this harness yet. |
| M4 (planned) | An upstream server at an HTTPS URL, with OAuth sign-in. | The same URL form, in the same entry of the configuration. |
| M5 (planned) | In a zig-sdk server that embeds the bridge, the `initialize` of the harness goes to the bridge. | By default, the embedded server answers `server/discover` itself. The harness then speaks revision 2026-07-28, and a tool that asks for input cannot complete<sup>[5](#ref-5)</sup>. The option `.discover = .refuse` sends the harness to the bridge. |

## Troubleshooting

VS Code writes the messages of each MCP server to an Output channel. The channel also has the stderr lines of the bridge and of the upstream server, each at the Warning level. Each line of the bridge has the form `mcp-bridge-vscode: <scope>: <level>: <text>`. A line without this start comes from the upstream server.

The scope `bridge` is the core module, and the scope `vscode` is the executable. The scopes `mcp_client`, `mcp_stdio` and `mcp_router` come from zig-sdk. An error line about the arguments names the option, but never its value.

### Steps to see more lines

1. Run **MCP: List Servers**, select the server, then select **Show Output**.
2. In the Output view, set the level of the channel to Debug or Trace. At Debug, VS Code writes each JSON-RPC message.
3. As an alternative to step 2, add `"dev": {}` to the server entry. VS Code then writes the JSON-RPC messages at the Info level.
4. With `"dev": {}`, VS Code also opens the channel when the server starts.
5. Add `--log-level debug` before the `--` in `args`. Then the bridge also writes its debug lines:

   ```json
   "args": ["--log-level", "debug", "--", "/abs/path/your-server"]
   ```

At the debug level, the bridge writes one line for each upstream exchange: `upstream request <id> (<method>, round <n> of client request <id>): <outcome> after <ms> ms`. The line has no content of a frame. Other debug lines name each request of the bridge to VS Code, such as `request <id> (<method>): sent elicitation/create to the client as request "b-1"`.

### Messages in the Output channel

| Message | What it means |
| --- | --- |
| ``Waiting for server to respond to `initialize` request...`` | VS Code sent `initialize` and has no response yet. The bridge answers after the upstream server answers `server/discover`, or after `--discover-timeout` (60 s). If the message stays, examine the stderr lines of the upstream server. |
| `mcp-bridge-vscode: bridge: info: initialize from <name> <version>` | VS Code sent `initialize`. The bridge starts the upstream command. |
| `mcp-bridge-vscode: bridge: info: the upstream server is ready` | The upstream server answered `server/discover`, and VS Code gets the `initialize` result. |
| `mcp-bridge-vscode: bridge: warning: cannot start the upstream command: <error>` | The bridge cannot start `<command>`, and VS Code gets an error for `initialize`. Examine the path of the command in `args`. |
| `mcp-bridge-vscode: bridge: warning: server/discover failed: <error>` | The upstream server did not answer `server/discover`, or it answered with an error. VS Code gets an error for `initialize`. |
| `mcp-bridge-vscode: bridge: info: still waiting for the upstream server: <method> (request <id>, <n> s)` | The upstream server did not answer the request in 10 s. The line comes again each 30 s until the response or the time limit. |
| `mcp-bridge-vscode: bridge: warning: request <id> (<method>): no response in <limit>` | The request had no response in its time limit. VS Code gets -32603. |
| `mcp-bridge-vscode: bridge: warning: rejected request <id> (<method>): too many requests in flight` | VS Code sent a new request at the limit of requests in flight. The request gets -32603 at once. |
| `mcp-bridge-vscode: bridge: info: tool '<name>': added an items schema at '<pointer>' of the input schema` | An array schema of the tool had no `items`, or its `items` was false in JavaScript. The bridge added `items: {}`, so that VS Code shows the tool. |
| `mcp-bridge-vscode: bridge: info: tool '<name>': the input schema at '<pointer>' is too deep to examine` | The schema is deeper than 64 levels. The bridge did not examine the deeper part. |
| `mcp-bridge-vscode: bridge: info: still waiting for the answers of the client to the input requests of <method> (request <id>, <n> s)` | The upstream server asked for input, and VS Code did not answer all input requests yet. Answer the form, the URL or the sampling request in VS Code. |
| `mcp-bridge-vscode: bridge: warning: input request '<key>': the bridge refused the URL of a URL elicitation, and the upstream server gets decline` | The URL does not use `https`, or it uses `http` to a host that is not a loopback host. The URL can also have a backslash, or user information before the host. VS Code did not get the URL. |
| `mcp-bridge-vscode: bridge: warning: request <id> (<method>): the input requests of the upstream server failed: <detail>` | An input request or an answer of VS Code did not pass a check, or VS Code did not answer in time. `<detail>` gives the cause. |
| `mcp-bridge-vscode: bridge: info: request <id> (<method>): the client answered an input request with an error: <message>` | VS Code answered a sampling or roots request with an error. For example, the user refused a sampling request. The request of VS Code gets that error. |
| `mcp-bridge-vscode: bridge: warning: request <id> (<method>): no answers of the client in <limit> (input requests without an answer: <n> of <m>)` | VS Code did not answer all input requests of a round in 1 h. |
| `mcp-bridge-vscode: bridge: warning: request <id> (<method>): the upstream server asked for input in <n> rounds` | The upstream server asked for input in each of 10 rounds. The request gets -32603. |
| `mcp-bridge-vscode: bridge: warning: request <id> (<method>): the upstream server refused the request state after an input wait of <time>` | The answers came after the time limit of the state of the request, or the upstream server started again. Send the request again. |
| `mcp-bridge-vscode: bridge: warning: cannot start the listen stream: <error>. The client gets no list changes.` | The bridge cannot open the listen stream after `notifications/initialized`. |
| `mcp-bridge-vscode: bridge: warning: the listen stream ended: <error>. A new stream follows in <time>.` | The listen stream stopped, for example after a lost connection. After the wait, VS Code gets one list change for each declared list and one update for each subscribed resource. |
| `mcp-bridge-vscode: bridge: info: the upstream server ended the listen stream. A new stream follows in <time>.` | The upstream server ended the listen stream with a result. The bridge opens a new stream after the wait. |
| `mcp-bridge-vscode: bridge: warning: the upstream server refused the listen stream with the error <code>: <message>. The bridge sends no more list changes.` | VS Code gets no more notifications until the next change of the subscriptions. |
| `mcp-bridge-vscode: bridge: warning: the listen stream for a change of the subscriptions failed: <error>` | The new stream of `resources/subscribe` or `resources/unsubscribe` failed before its acknowledgment. VS Code gets an error, and the old subscriptions stay. |
| `mcp-bridge-vscode: mcp_stdio: warning: stdio server exited (exit code <n>); no restart is left` | zig-sdk writes this line when the upstream server stops. The line of the bridge about the exit comes after it. |
| `mcp-bridge-vscode: mcp_router: warning: dropped <frame>: <outcome>` | zig-sdk dropped a frame of the upstream server that it cannot read, for example a frame longer than `--max-line-bytes`. When the frame names a request in flight, that request fails. |
| `mcp-bridge-vscode: bridge: error: the upstream server exited with code <n>` | The upstream server stopped while VS Code was connected. The bridge answered each request in flight with -32603, and it exits with code 1. On POSIX, the line can name a signal instead of a code. |
| `mcp-bridge-vscode: vscode: warning: the bridge did not stop in 8 s after the end of stdin, thus it stops now` | A request did not stop after its cancellation. The watchdog stopped the bridge and the upstream server. |
| `mcp-bridge-vscode: vscode: error: the bridge stopped because of an internal error: <error>` | The bridge has an internal error, and it exits with code 1. |
| `mcp-bridge-vscode: vscode: error: the option <option> is not known` | The arguments are not valid. The usage comes after the line, and the bridge exits with code 2. The other texts name a missing command, a missing value or a value that is not valid. |
| `Process exited with code <n>` | The bridge stopped. Code 1 means that the upstream server stopped, or that the bridge has an internal error. Code 2 means that the arguments are not valid. |
| `<n> tools have invalid JSON schemas and will be omitted` | VS Code checks the input schema of each tool against JSON Schema draft-07. It does not show the tools that fail. Correct the schemas in the upstream server. |
| `MPC <code>: <message>` | The server sent an error response. VS Code writes "MPC" in place of "MCP". The [error table](Translation-Rules#error-table) gives the messages of the bridge. A different message comes from the upstream server. |

## References

1. <a name="ref-1"></a> [MCP specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25): Model Context Protocol Specification 2025-11-25.
2. <a name="ref-2"></a> [MCP-SPEC-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-spec-2026-07-28): Model Context Protocol Specification 2026-07-28.
3. <a name="ref-3"></a> [GitHub copilot-cli issue 4870](https://github.com/github/copilot-cli/issues/4870): The Copilot runtime sends `initialize` after -32601 for `server/discover`.
4. <a name="ref-4"></a> [GitHub copilot-cli issue 4888](https://github.com/github/copilot-cli/issues/4888): `initialize` after a time limit or after a discover result that the runtime cannot use. The issue is open.
5. <a name="ref-5"></a> [GitHub copilot-cli issue 4834](https://github.com/github/copilot-cli/issues/4834): Multi round-trip requests in the Copilot runtime. The issue is open.
6. <a name="ref-6"></a> [VS Code issue 329848](https://github.com/microsoft/vscode/issues/329848): Revision 2026-07-28 in VS Code.
7. <a name="ref-7"></a> [`mcpServerRequestHandler.ts`](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/mcp/common/mcpServerRequestHandler.ts): The requests of the Local harness to a server.
8. <a name="ref-8"></a> [VS Code issue 339276](https://github.com/microsoft/vscode/issues/339276): An array parameter without `items` blocks the tools of a server.
9. <a name="ref-9"></a> [MCP-STDIO-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-stdio-2026-07-28): The stdio transport 2026-07-28.
10. <a name="ref-10"></a> [MCP-MRTR-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-mrtr-2026-07-28): Multi round-trip requests 2026-07-28.
11. <a name="ref-11"></a> [MCP-DISCOVER-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-discover-2026-07-28): `server/discover` 2026-07-28.
12. <a name="ref-12"></a> [MCP elicitation 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation): Elicitation in revision 2025-11-25, with `elicitationId` for the URL mode.
13. <a name="ref-13"></a> [MCP-SUBSCRIPTIONS-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-subscriptions-2026-07-28): Subscriptions 2026-07-28.
14. <a name="ref-14"></a> [MCP-EXT-APPS](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-ext-apps): The MCP Apps extension.
15. <a name="ref-15"></a> [VS Code issue 261611](https://github.com/microsoft/vscode/issues/261611): The tool list after a tool call that changes it.
16. <a name="ref-16"></a> [VS Code MCP source](https://github.com/microsoft/vscode/tree/main/src/vs/workbench/contrib/mcp): The MCP client of VS Code.
17. <a name="ref-17"></a> [`bridges/vscode/README.md`](https://github.com/ChristianPresley/zig-bridge-sdk/blob/main/bridges/vscode/README.md): The build, the configuration and the messages of the `vscode` bridge.
