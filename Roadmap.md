# Roadmap

<!-- ste: descriptive | reviewed: 2026-10-07 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.4.0-stack@cda66dc bridge-sdk=0.0.0@af8a15d -->

This page is the plan of record of zig-bridge-sdk. It lists the milestones M0 to M5 and their state, the changes that the bridges need in zig-sdk, the open items and the deferred items. The page follows the approved plan of the project. The plan gives no dates. Each milestone has one pull request, and each pull request starts from the pull request of the milestone before it. Milestones M0 to M3 are on `main`, M4 is in progress, and M5 comes after M4.

**Applies to:** zig-bridge-sdk at milestone M3 (`main` at `af8a15d`), before its first release. zig-sdk at commit `cda66dc` of the 0.4.0 stack, until the release of zig-sdk 0.4.0.

## Milestones

The first bridge is the `vscode` bridge for Visual Studio Code (VS Code). The milestones add its parts in this order. A merge is a signed fast-forward push of the head of a pull request to `main`. Thus the commit on `main` after a merge is the last commit of the pull request.

| Milestone | Deliverables | State |
| --- | --- | --- |
| M0 Scaffold | The package `bridge_sdk` with the modules `bridge` and `vscode` and the executable `mcp-bridge-vscode`. zig-sdk 0.3.0 at commit `c1f55f0` as the only dependency. The conventions of zig-sdk: the documentation linter, the dictionary, the commit policy and the version check. A fixture server, and the schemas of both revisions as test fixtures. CI, with a stub of the consumer job. The wiki pages [Home](Home), Roadmap and [Threat Model](Threat-Model). The trademark notice. Root commits with Conventional Commits messages. | Done. Pull request [#1](https://github.com/ChristianPresley/zig-bridge-sdk/pull/1), `main` at `bba672c`. |
| M1 Front end and stdio upstream | The stdio front end for revision 2025-11-25: the lifecycle, a reader that never blocks, and an error with the recovered id for a bad line. The upstream child process, the detection of its exit, and a debug line for each upstream exchange. `initialize` through `server/discover`. The forwarded requests with the result rules and the `items` fix for array schemas. The error table, the time limits, progress, the exit on upstream loss, a bounded stop at the end of input with a watchdog, and diagnostics. The rules for the Copilot client of VS Code, which can send `server/discover` before `initialize`. The command line `mcp-bridge-vscode [options] -- <command>`. In M1, the bridge removed elicitation, sampling and roots from the capabilities toward the server. It also removed `listChanged`, `subscribe` and logging from the capabilities toward VS Code. M2 and M3 give these capabilities again when the other side declares them. | Done. Pull request [#2](https://github.com/ChristianPresley/zig-bridge-sdk/pull/2), `main` at `7e72ef4`. |
| M2 Input requests | The bridge drives the multi round-trip requests (MRTR) of the server<sup>[1](#ref-1)</sup>. It sends each input request to VS Code as a request of revision 2025-11-25: `elicitation/create`, `sampling/createMessage` or `roots/list`. A table of pending requests, the input checks, the round rules and a cap on the input requests of a round. | Done. Pull request [#3](https://github.com/ChristianPresley/zig-bridge-sdk/pull/3), `main` at `52a929e`. |
| M3 Notifications and subscriptions | The `subscriptions/listen` stream, with a new stream after a loss<sup>[2](#ref-2)</sup>. `resources/subscribe` and `resources/unsubscribe`. `logging/setLevel` and the log messages of the upstream server. The pass-through of the `_meta` keys `traceparent`, `tracestate` and `vscode.*`. The order of events relative to responses on stdio. The pin of zig-sdk moved to commit `cda66dc` of the 0.4.0 stack. | Done. Pull request [#5](https://github.com/ChristianPresley/zig-bridge-sdk/pull/5), `main` at `af8a15d`. |
| M4 HTTP upstream | An upstream server on HTTPS, with OAuth sign-in. See [Milestone M4 in detail](#milestone-m4-in-detail). Needs zig-sdk 0.4.0, with the changes J and K. | In progress. No pull request yet. |
| M5 Embedded bridge | `serveStdioAuto(in, out)` in `bridge`, and `vscode.serveStdio`. With them, a 2026-07-28 server serves both revisions on one stdio connection. The first line of the client selects the revision. An `initialize` goes to the bridge through a `ClientLink`. The server answers a first `server/discover` and selects the revision at the next request. The option `.discover = .refuse`, off by default. Embedders take `mcp` from the bridge package. The full consumer job in CI. | Planned |

## Milestone M4 in detail

Milestone M4 is in progress, and this table is its plan. The code on `main` has none of these parts yet.

| Part | Content |
| --- | --- |
| URL and headers | The upstream is an `https` URL. An `http` URL is valid only for a loopback host. `--header-env Name=VAR` takes a secret header value from an environment variable. `--header K:V` is for values that are not secret. The bridge refuses reserved header names. A static `Authorization` header and OAuth cannot occur together. |
| Client registration | In this order<sup>[3](#ref-3)</sup>: a pre-registered client (`--client-id` and `--client-issuer`, with the secret from the environment), a client ID metadata document (`--client-metadata-url`), then dynamic client registration. The default metadata document is the `client.json` of the project on GitHub Pages. A wrapper of the `auth_provider` records registration errors for clear messages. |
| Sign-in | The bridge validates the authorization URL. Then it opens the URL without a shell: `ShellExecuteW` on Windows, and `$BROWSER`, `open` or `xdg-open` on other systems. It also writes the URL once to standard error. A loopback receiver on `127.0.0.1` at a fixed port (`--redirect-port`) takes one redirect, with a check of `state`, head limits and a 5 min deadline. |
| Sign-in after the start | Before `notifications/initialized`, the bridge opens the browser directly. A later challenge goes to VS Code as a URL elicitation, one flow at a time, with a cooldown and one step-up attempt. |
| OAuth identity | The fixed `client_name` `mcp-bridge-vscode (zig-bridge-sdk)`, a keychain service of the bridge, and a storage identity from the bridge name, the `--account` label and the redirect URI. |
| Token storage | The keychain of the host first, without prompts on a system without a display. The file store needs a key from `MCP_BRIDGE_TOKEN_KEY` or `--token-key-file`. If there is no key, the bridge keeps the tokens in memory only. `--token-store` selects the store. |
| Accounts | The `logout` command with `--account <name>` or `--all`, and a clear message when the authorization server no longer knows the registered client. |
| Test and environment options | `--no-browser`, `--ca-file` (zig-sdk change J) and proxies (zig-sdk change K). In the MCP sandbox of VS Code (`SANDBOX_RUNTIME=1`) without a stored token, `initialize` fails at once with a message that names the sandbox. Documentation for remote hosts, WSL and Dev Containers. |
| Icons | The bridge removes the `http:`, `https:` and `file:` icons of an HTTP upstream. VS Code drops `http:` and `https:` icons of a stdio server, and it gives `file:` icons a trust that a remote server must not get. |

## Changes in zig-sdk 0.4.0

Milestones M3, M4 and M5 need zig-sdk 0.4.0 with these changes. The changes come in three stacked pull requests on zig-sdk, and then the release 0.4.0. Pull request #23 has the changes A, B, E and I, and pull request #24 has C, G and H. Both are on the `main` branch of zig-sdk. Pull request #25 has J and K, and it is open. The plan has no change D.

Until the release, the bridge pins commit `cda66dc` of zig-sdk. That commit is on the branch of pull request #25, and it has all the changes of this table. After the release, the bridge moves its pin to the commit of the tag `v0.4.0`. Milestones M1 and M2 used zig-sdk 0.3.0. Pull request #23 also moved the notification callback of the stdio client into its spawn options. The bridge uses that callback for the log messages of a stdio upstream.

| Change | Content | Milestone | State |
| --- | --- | --- | --- |
| A | `RequestOptions.log_level`: a log level for one request, which `buildMeta` uses instead of the level of the client. | M3 | Merged, [zig-sdk #23](https://github.com/ChristianPresley/zig-sdk/pull/23) |
| B | `RequestOptions.meta`: more `_meta` entries for one request. A key that fails `validateKey` or that the SDK owns gives `error.InvalidMeta`. | M3 | Merged, [zig-sdk #23](https://github.com/ChristianPresley/zig-sdk/pull/23) |
| C | The server sends the acknowledgment of a listen stream before `publish` can see the subscription, on all transports. `ClientLink` writes the frames of one request one at a time, and its doc header tells its limits. | M3, M5 | Merged, [zig-sdk #24](https://github.com/ChristianPresley/zig-sdk/pull/24) |
| E | The collector parses notifications into a scratch arena for each frame, and `params` are valid only during the callback. The changelog of zig-sdk lists this change of behavior under "Changed". | M3, M4 | Merged, [zig-sdk #23](https://github.com/ChristianPresley/zig-sdk/pull/23) |
| G | A size limit for each event in `sse.Parser`, on every SSE response, and no limit for the full stream. It comes only together with E. | M4 | Merged, [zig-sdk #24](https://github.com/ChristianPresley/zig-sdk/pull/24) |
| H | The client reports failures. The router fails the request of a frame that it cannot read, and it logs each frame that it drops. An HTTP body over the limit is not retryable. The diagnostics have the HTTP status and the exit status of the stdio child. | M3 to M5 | Merged, [zig-sdk #24](https://github.com/ChristianPresley/zig-sdk/pull/24) |
| I | `RequestOptions.inline_notifications`, off by default: the router calls `on_notification` on the reader task, in the order of the server. | M3 | Merged, [zig-sdk #23](https://github.com/ChristianPresley/zig-sdk/pull/23) |
| J | A trust option (`ca_bundle`) for `OAuthClient` and its fetcher. The client reads the stored token record again before a refresh and after `grant_refused`, and never writes cleared tokens over a newer record. | M4 | Open, [zig-sdk #25](https://github.com/ChristianPresley/zig-sdk/pull/25) |
| K | Proxies: `CONNECT` through `HTTPS_PROXY` or `ALL_PROXY`, with `NO_PROXY`, in the HTTP client and in the OAuth fetcher. | M4 | Open, [zig-sdk #25](https://github.com/ChristianPresley/zig-sdk/pull/25) |

## Open items

| Item | State |
| --- | --- |
| An optional VS Code extension that bundles `mcp-bridge-vscode`, with `lm.registerMcpServerDefinitionProvider`<sup>[4](#ref-4)</sup> and a `.vsix` package for each platform | Decision needed by the user, not planned. The extension cannot wrap the servers that the user configures. It adds TypeScript tooling to a project that uses only Zig. Its delivery to the agent host of VS Code has no test. |
| GitHub Pages for the client ID metadata document `site/vscode/client.json` | Planned for M4. The user confirms the change of the repository setting first. `CODEOWNERS` and rulesets protect the file. |
| Rulesets for `main` and for the tags `v*` | Done. The ruleset `main-protection` requires signed commits, a linear history and the checks `fmt-lint`, `commit-policy`, `consumer` and `test` in Debug on the three systems. It also blocks the deletion of `main`. The ruleset `release-tags` requires signatures for the tags `v*`, and it blocks their deletion and their update. |
| Release 0.1.0, source only | Planned after M5. Before the release, the pin of zig-sdk moves to the commit of the tag `v0.4.0`. |

## Deferred

The project records these items. The milestones M0 to M5 do not contain them.

| Item | Use cases | Constraints |
| --- | --- | --- |
| An HTTP front end: a legacy Streamable HTTP endpoint that the bridge serves<sup>[5](#ref-5)</sup> | VS Code in a web browser only, where the extension host cannot start a stdio server<sup>[6](#ref-6)</sup>. Servers on a central host that users add by URL, for example an HTTP form of `serveStdioAuto`. | After the first POST, no HTTP status of 300 or more, except the 400 or 404 retry for `Mcp-Session-Id`. No 4xx status on the first POST<sup>[7](#ref-7)</sup>. A real `Mcp-Session-Id` for each connection, with its own state. SSE for the messages from the server to the client. Answers to cross-origin preflight requests, and `Mcp-Session-Id` in the exposed headers. Authorization toward VS Code. |
| Enterprise-managed authorization (ID-JAG) in the bridge<sup>[8](#ref-8)</sup> | Organizations that control the access to their servers through their identity provider. | The settings `oauth.clientId` and `oauth.enterpriseManaged` of `mcp.json` do not apply to the stdio entry of the bridge. For a server that accepts a static token, `--header-env` with `Authorization` is the alternative. |

The bridge does not support VS Code in a web browser only. That VS Code cannot start a stdio server, and the bridge is a stdio server.

The front end uses stdio, so the plan leaves out the HTTP parts of revision 2025-11-25: the `Mcp-*` headers, `Last-Event-ID`, the HTTP+SSE transport and `DELETE`. The bridge also does not translate the core `tasks` of revision 2025-11-25.

## References

1. <a name="ref-1"></a> [MCP-MRTR-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-mrtr-2026-07-28): Multi round-trip requests 2026-07-28.
2. <a name="ref-2"></a> [MCP-SUBSCRIPTIONS-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-subscriptions-2026-07-28): Subscriptions 2026-07-28.
3. <a name="ref-3"></a> [MCP-AUTH-CLIENTREG-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-auth-clientreg-2026-07-28): Client registration 2026-07-28.
4. <a name="ref-4"></a> [`vscode.d.ts`](https://github.com/microsoft/vscode/blob/main/src/vscode-dts/vscode.d.ts): The extension API of VS Code.
5. <a name="ref-5"></a> [MCP-TRANSPORTS-2025-11-25](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-transports-2025-11-25): Transports 2025-11-25.
6. <a name="ref-6"></a> [`mainThreadMcp.ts`](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/api/browser/mainThreadMcp.ts): The MCP part of the main thread of VS Code.
7. <a name="ref-7"></a> [`extHostMcp.ts`](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/api/common/extHostMcp.ts): The HTTP client of VS Code for MCP servers.
8. <a name="ref-8"></a> [MCP-EXT-AUTH-ENTERPRISE](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-ext-auth-enterprise): Enterprise-managed authorization extension.
