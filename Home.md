# zig-bridge-sdk

<!-- ste: descriptive | reviewed: 2026-10-06 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.3.0 bridge-sdk=0.0.0 -->

zig-bridge-sdk is a Zig package of MCP bridges. A bridge connects a client of the earlier MCP revision 2025-11-25<sup>[1](#ref-1)</sup> to a server of revision 2026-07-28<sup>[2](#ref-2)</sup>. For all traffic to the server, the bridge uses the client of zig-sdk<sup>[3](#ref-3)</sup>. The first bridge is for Visual Studio Code (VS Code). The project is at milestone M0. The package, the build, the test fixtures and the documentation tools exist, but the runtime of the bridge does not exist yet.

**Applies to:** zig-bridge-sdk at milestone M0, before its first release. zig-sdk 0.3.0, Zig 0.16.0<sup>[4](#ref-4)</sup>, MCP 2025-11-25 toward the client and MCP 2026-07-28 toward the server.

## Bridges

Each bridge has a key: the name of the product that it bridges for. The key names the module, the executable and the directory of the bridge. The core module `bridge` has the parts that all bridges share, and each bridge declares one `bridge.Profile`. The package also exports the `mcp` module of zig-sdk, so that an application and the bridges use the same types. The only dependency is zig-sdk 0.3.0.

| Key | Product | Module | Executable | State |
| --- | --- | --- | --- | --- |
| `vscode` | VS Code | `vscode`, in `bridges/vscode/vscode.zig` | `mcp-bridge-vscode`, in `bridges/vscode/main.zig` | Milestone M0. The profile and the build exist. The executable shows only its version and its usage. Milestones M1 to M5 add the runtime. |

## The `vscode` bridge for Visual Studio Code

This is the plan of the `vscode` bridge. After milestone M1, VS Code starts `mcp-bridge-vscode` as a stdio server. The bridge then starts the upstream server and translates the requests and the results between the two revisions. Milestone M2 adds elicitation, sampling and roots, and M3 adds notifications and subscriptions. M4 adds an upstream server on HTTPS with OAuth sign-in, and M5 lets a 2026-07-28 server embed the bridge. The [Roadmap](Roadmap) gives the details of each milestone.

## Build

The project gives no prebuilt binaries. You build the bridge from the source with Zig 0.16.0:

```
zig build -Doptimize=ReleaseSafe
```

The executable `mcp-bridge-vscode` is then in `zig-out/bin/`. Until milestone M1, it shows only its version and its usage.

## Pages

- [Roadmap](Roadmap) is the plan of record. It lists the milestones M0 to M5, the changes in zig-sdk, the open items and the deferred items.
- [Threat Model](Threat-Model) maps the planned security requirements of the bridge to modules and tests.
- The planned pages Architecture, Package Model, VS Code and Translation Rules come with the milestones that add the runtime.

## How the wiki is written

Every page uses the project profile of ASD-STE100 Simplified Technical English<sup>[5](#ref-5)</sup>. The repository file `docs/style/ste-profile.md` describes the profile. The references of each page link to the Bibliography of the zig-sdk wiki or to other stable sources.

## Trademarks

Visual Studio Code and VS Code are trademarks of Microsoft Corporation. This project has no affiliation with Microsoft, and Microsoft does not endorse it.

## References

1. <a name="ref-1"></a> [MCP-CHANGELOG-2025-11-25](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-changelog-2025-11-25): Key changes of revision 2025-11-25.
2. <a name="ref-2"></a> [MCP-SPEC-2026-07-28](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-spec-2026-07-28): Model Context Protocol Specification 2026-07-28.
3. <a name="ref-3"></a> [zig-sdk 0.3.0](https://github.com/ChristianPresley/zig-sdk/releases/tag/v0.3.0): The MCP SDK for Zig, release 0.3.0.
4. <a name="ref-4"></a> [ZIG-0.16-RELNOTES](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#zig-016-relnotes): Zig 0.16.0 release notes.
5. <a name="ref-5"></a> [STE100](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#ste100): ASD-STE100 Simplified Technical English, Issue 9.
