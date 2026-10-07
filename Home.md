# zig-bridge-sdk

<!-- ste: descriptive | reviewed: 2026-10-07 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.4.0-stack@cda66dc bridge-sdk=0.0.0@af8a15d -->

zig-bridge-sdk is a Zig package of MCP bridges. A bridge connects a client of the earlier MCP revision 2025-11-25<sup>[1](#ref-1)</sup> to a server of revision 2026-07-28<sup>[2](#ref-2)</sup>. For all traffic to the server, the bridge uses the client of zig-sdk<sup>[3](#ref-3)</sup>. The first bridge is for Visual Studio Code (VS Code). Milestones M0 to M3 are on `main`, thus the `vscode` bridge forwards the requests, the input requests and the notifications over stdio. Milestone M4 is in progress, and M5 comes after it.

**Applies to:** zig-bridge-sdk on `main` at commit `af8a15d`, with the milestones M0 to M3 and before its first release. zig-sdk at commit `cda66dc` of the 0.4.0 stack, Zig 0.16.0<sup>[4](#ref-4)</sup>, MCP 2025-11-25 toward the client and MCP 2026-07-28 toward the server.

## Bridges

Each bridge has a key: the name of the product that it bridges for. The key names the module, the executable and the directory of the bridge. The core module `bridge` has the parts that all bridges share, and each bridge declares one `bridge.Profile`. The package also exports the `mcp` module of zig-sdk, so that an application and the bridges use the same types. The only dependency is zig-sdk, at commit `cda66dc` of the 0.4.0 stack until the release of zig-sdk 0.4.0.

| Key | Product | Module | Executable | State |
| --- | --- | --- | --- | --- |
| `vscode` | VS Code | `vscode`, in `bridges/vscode/vscode.zig` | `mcp-bridge-vscode`, in `bridges/vscode/main.zig` | Milestone M3: the runtime over stdio (M1), the input requests (M2) and the notifications (M3). M4 is in progress, and M5 has no code yet. |

## The `vscode` bridge for Visual Studio Code

VS Code starts `mcp-bridge-vscode` as a stdio server. The bridge starts the upstream command and answers `initialize` with the result of `server/discover`. Then it translates the requests and the results between the two revisions (M1). It sends the input requests of the upstream server to VS Code as elicitation, sampling and roots requests (M2). It keeps a listen stream open for the list changes and the resource updates of the upstream server (M3). It also sends the log messages of the upstream server to VS Code.

The plan has two more milestones. M4, in progress, adds an upstream server on HTTPS with OAuth sign-in. M5 lets a 2026-07-28 server embed the bridge. The [Roadmap](Roadmap) gives the details and the state of each milestone.

## Build

The project gives no prebuilt binaries. You build the bridge from the source with Zig 0.16.0:

```
zig build -Doptimize=ReleaseSafe
```

The executable `mcp-bridge-vscode` is then in `zig-out/bin/`. The [VS Code](VS-Code) page gives its options and the configuration of VS Code.

## Pages

- [Roadmap](Roadmap) is the plan of record. It lists the milestones M0 to M5, the changes in zig-sdk, the open items and the deferred items.
- [Threat Model](Threat-Model) maps the security requirements of the bridge to modules and tests. The rows of M4 are a plan.
- [Architecture](Architecture) describes the modules, the path of a request, the lifecycle, the error table and the parts of zig-sdk that the bridge uses.
- [Package Model](Package-Model) describes the package, `bridge.Profile`, the `mcp` module for embedders, the steps to add a bridge and the brand checks.
- [VS Code](VS-Code) describes the contract of VS Code that the `vscode` bridge serves, and the harness that each milestone serves. It also gives the configuration of VS Code and the steps to find the cause of a problem.
- [Translation Rules](Translation-Rules) gives the rules between the two revisions: `initialize`, the forwarded requests, the results, the progress and the cancellation. It also has the error table, the input requests, the listen stream, the logging and the `_meta` keys.

## How the wiki is written

Every page uses the project profile of ASD-STE100 Simplified Technical English<sup>[5](#ref-5)</sup>. The repository file `docs/style/ste-profile.md` describes the profile. The references of each page link to the Bibliography of the zig-sdk wiki or to other stable sources.

## Trademarks

Visual Studio Code and VS Code are trademarks of Microsoft Corporation. This project has no affiliation with Microsoft, and Microsoft does not endorse it.

## References

1. <a name="ref-1"></a> [MCP-CHANGELOG-2025-11-25](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-changelog-2025-11-25): Key changes of revision 2025-11-25.
2. <a name="ref-2"></a> [MCP-SPEC-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-spec-2026-07-28): Model Context Protocol Specification 2026-07-28.
3. <a name="ref-3"></a> [zig-sdk at `cda66dc`](https://github.com/ChristianPresley/zig-sdk/tree/cda66dc616ce01ad69e8c7ea716416c324669a54): The MCP SDK for Zig, at the commit that the bridge pins.
4. <a name="ref-4"></a> [ZIG-0.16-RELNOTES](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#zig-016-relnotes): Zig 0.16.0 release notes.
5. <a name="ref-5"></a> [STE100](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#ste100): ASD-STE100 Simplified Technical English, Issue 9.
