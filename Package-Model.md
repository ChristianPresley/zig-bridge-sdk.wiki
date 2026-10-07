# Package Model

<!-- ste: descriptive | reviewed: 2026-10-07 | applies: mcp=2025-11-25,2026-07-28 zig=0.16.0 zig-sdk=0.4.0-stack@cda66dc bridge-sdk=0.0.0@af8a15d -->

This page describes how the Zig package `bridge_sdk` holds the bridges. The package has one core module, `bridge`, and one module and one executable for each product. The key of a bridge is the name of its product, after a check of the brand guidelines that the vendor publishes. The package also exports the `mcp` module of zig-sdk, so that an embedder uses only one zig-sdk. The page also gives the steps to add a bridge and the record of each brand check.

**Applies to:** zig-bridge-sdk 0.0.0 on `main` at commit `af8a15d`, with the milestones M0 to M3 and before the first release. zig-sdk at commit `cda66dc`, before the release of zig-sdk 0.4.0. Zig 0.16.0<sup>[1](#ref-1)</sup>.

## The package

The repository is one Zig package<sup>[2](#ref-2)</sup> with the name `bridge_sdk`. Its `build.zig.zon` has the version 0.0.0 and the `minimum_zig_version` 0.16.0. The only dependency is `mcp`, the package of zig-sdk. `build.zig.zon` pins it with a `git+https` URL with a commit, and with the hash of the package. The `.paths` list has `build.zig`, `build.zig.zon`, `src`, `bridges`, `LICENSE`, `NOTICE` and `README.md`.

| Name | Kind | Root source file | Imports |
| --- | --- | --- | --- |
| `bridge` | Module | `src/bridge.zig` | `mcp` and `build_options` |
| `vscode` | Module | `bridges/vscode/vscode.zig` | `mcp` and `bridge` |
| `mcp` | Module | The root of the pinned zig-sdk | None |
| `mcp-bridge-vscode` | Executable | `bridges/vscode/main.zig` | `vscode`, `bridge` and `mcp` |

`build_options` gives the version of the package to `bridge.version`. `mcp-bridge-vscode --version` shows it. The `initialize` result also has it when the upstream server sends no server information. The build also makes the executable `bridge-fixture-server` for the tests. Only the step `fixture-server` installs it.

The [Architecture](Architecture) page describes the modules of the core and the path of a request.

## One module and one executable for each product

Each bridge has a key. The key names the directory `bridges/<key>/`, the module `<key>` and the executable `mcp-bridge-<key>`. The module declares the settings of the product as one `bridge.Profile`. The first bridge is for Visual Studio Code (VS Code), with the key `vscode`.

| Part | The `vscode` bridge |
| --- | --- |
| Directory | `bridges/vscode/` |
| Module | `vscode`, with the root `bridges/vscode/vscode.zig` |
| Executable | `mcp-bridge-vscode`, with the root `bridges/vscode/main.zig` and the command line in `bridges/vscode/cli.zig` |
| Profile | `vscode.profile` |
| Tests | `bridges/vscode/test/`, and the build step `test-vscode` |
| Run step | `run-vscode` |
| README | `bridges/vscode/README.md` |

The product is a property of the executable. The core never chooses a profile from the `clientInfo` of the client, and the package has no generic profile. The `.paths` list, the `fmt` step and `lint-docs` include all of `bridges/`.

## `bridge.Profile`

`bridge.Profile` in `src/bridge.zig` holds the settings of one product. `bridge.Frontend` and `bridge.translate` take it as `*const Profile`. `vscode.serve` gives `&vscode.profile` to `Frontend.init`.

| Field | Default | Use | Value in `vscode.profile` |
| --- | --- | --- | --- |
| `name` | None | The name of the executable. Each log line has it as its tag, and `--version` shows it. The `initialize` result has it when the upstream server sends no server information and the fallback name is empty. | `mcp-bridge-vscode` |
| `reply_protocol_version` | `"2025-11-25"` | The `protocolVersion` of the `initialize` result<sup>[3](#ref-3)</sup>. | The default |
| `request_id_prefix` | `"b-"` | The prefix of the string ids of the requests of the bridge to the client. | The default |
| `meta_passthrough.keys` | No keys | The `_meta` keys of a client request that go to the upstream server. | `traceparent` and `tracestate` |
| `meta_passthrough.prefixes` | No prefixes | The `_meta` key prefixes of a client request that go to the upstream server. | `vscode.` |
| `quirks.normalize_array_items` | `false` | Each array schema of a tool `inputSchema` without `items` gets `items: {}`. | `true` |
| `quirks.drop_non_object_output_schema` | `false` | Each tool loses an `outputSchema` whose root does not have `type: "object"`. | `true` |
| `quirks.strict_legacy_results` | `false` | Remove the values of revision 2026-07-28 that revision 2025-11-25 does not allow in a result. | `false` |

`Profile.MetaPassthrough.allows` gives true for a key in `keys` and for a key that starts with a prefix in `prefixes`. `translate.passMeta` then also removes each key that `mcp.protocol.meta.validateKey` refuses. It also removes each key of zig-sdk and each key with a reserved prefix.

The values of `vscode.profile` have these reasons, from the comments of `bridges/vscode/vscode.zig`:

- `normalize_array_items`: the Copilot extension of VS Code stops each request when an array schema has no `items`<sup>[4](#ref-4)</sup>.
- `drop_non_object_output_schema`: VS Code does not read the output schema. The TypeScript SDK 1.x refuses a `tools/list` result with an output schema that is not an object schema.
- `strict_legacy_results` is off: VS Code reads the results of revision 2026-07-28, and the MCP Apps<sup>[5](#ref-5)</sup> need them without a change.

These settings are not in the profile. `bridge.Frontend.Options` holds them for each connection:

- `capability_mask` and `reply_mask`: the capabilities for the upstream server, and the capabilities for the `initialize` result.
- `fallback_name`: the `serverInfo.name` when the upstream server sends none. `mcp-bridge-vscode` takes it from `--name`, or from the file name of the upstream command without its extension.
- `timeouts`, `discover_timeout`, `max_line_bytes`, `max_in_flight_requests`, `shutdown_grace` and `max_input_requests_per_round`.

The plan also has a discover policy for M5 (`.discover = .refuse`, off by default). It is not on `main`.

## The `mcp` module and embedders

`build.zig` exports the `mcp` module of the pinned zig-sdk with `b.modules.put(b.graph.arena, "mcp", mcp)`. In the source code, `bridge.mcp` and `vscode.mcp` are the same module. An embedder is a package that uses a bridge module and the `mcp` module together. Milestone M5 plans an API that puts a bridge into the executable of a zig-sdk server.

An embedder must use exactly one zig-sdk: the commit and the hash in the `build.zig.zon` of `bridge_sdk`. Do one of these steps:

- Get `mcp` from the package: `b.dependency("bridge_sdk", .{ .target = target, .optimize = optimize }).module("mcp")` in `build.zig`. In the source code, `@import("vscode").mcp` is the same module.
- Pin the zig-sdk commit and hash of `bridge_sdk`. Give `b.dependency` the same `.target` and `.optimize` arguments for zig-sdk and for `bridge_sdk`.

When the two `mcp` modules are not the same, Zig 0.16.0 shows one of these errors:

| Error | Cause |
| --- | --- |
| `expected type '*mcp.server.Server', found '*mcp.server.Server'` | The package has a second zig-sdk, for example from a different commit. The types of the two `mcp` modules are then different. |
| `file exists in modules 'mcp' and 'mcp0'` | The package pins the same zig-sdk, but it gives `b.dependency` different arguments. Zig then makes two `mcp` modules from the same files. |

The example in `examples/consumer/` takes `vscode` and `mcp` from the package. A `comptime` check stops its build when `vscode.mcp` is not its `mcp`. The CI job `consumer` builds the example from a tarball of the commit, so the job also checks the `.paths` list.

A change of the zig-sdk pin is a minor release of zig-bridge-sdk. From milestone M5, the `mcp` types are a part of the public API of the `vscode` module. The repository file `VERSIONING.md` gives the rules of the pin.

## Steps to add a bridge for a new product

1. Read the brand guidelines and the trademark guidelines that the vendor of the product publishes.
2. Select the key from the result of that check.
3. Record the result, the URL and the date of the check in the section [Brand checks](#brand-checks).
4. Make the directory `bridges/<key>/` for all files of the bridge.
5. Write the module `bridges/<key>/<key>.zig`. Declare `pub const profile: bridge.Profile` and a `serve` function.
6. In the module, export `mcp` and `bridge` again, as `bridges/vscode/vscode.zig` does.
7. Write a short `bridges/<key>/main.zig`. Set `std_options.logFn` to `bridge.log.tagged(profile.name)`.
8. Use the exit codes of `mcp-bridge-vscode`: 0 at the end of stdin, 1 for a failure, 2 for bad arguments.
9. In `build.zig`, add the module `<key>` with the imports `mcp` and `bridge`.
10. In `build.zig`, add the executable `mcp-bridge-<key>` and the steps `run-<key>` and `test-<key>`.
11. Add the tests of the module and of the executable to the step `test`.
12. Write transcript tests in `bridges/<key>/test/`. Give them the vendored schemas with `addSchemaImports` in `build.zig`.
13. Check each frame of the bridge against the schemas of the two revisions.
14. Write `bridges/<key>/README.md` with the build, the configuration of the client and the trademark notice.
15. Write a wiki page for the bridge. Add a row to the table of bridges on [Home](Home).
16. Add the entries of the bridge to `CHANGELOG.md` under `[Unreleased]`, with the key as the part.
17. Run `zig build fmt test lint-docs`.

The command line parser of the `vscode` bridge is in `bridges/vscode/cli.zig`. The plan moves the shared parts of the command line into the core only when a second product comes.

## Brand checks

Before a key goes into the names of a bridge, the project reads the brand guidelines of the vendor. This section records each check. A record is not legal advice.

### `vscode`

| Item | Record |
| --- | --- |
| Product | Visual Studio Code (VS Code), from Microsoft |
| Guidelines | The brand guidelines of VS Code<sup>[6](#ref-6)</sup>, and the trademark guidelines of Microsoft<sup>[7](#ref-7)</sup> |
| URL | `https://code.visualstudio.com/brand` and `https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks` |
| Date of the check | 2026-10-06 |
| Result | The brand page does not allow the product name in the name of a product or service, on a website or in a domain name. For content that works with VS Code, it approves names of the form `<name> for Visual Studio Code`. The trademark guidelines of Microsoft ask for a trademark notice. They do not allow text that suggests an affiliation with Microsoft or an endorsement by Microsoft. The brand page also asks writers not to use the forms `vscode`, `VSCode`, `VSC` or `Code` for the product. |
| Decision | The approved plan of the project, 2026-10-06. Keep the key `vscode` for the module, the directory `bridges/vscode/` and the executable `mcp-bridge-vscode`. Add a trademark notice. |

The decision came before milestone M0, because M0 made these names. A later change of the key changes the paths in VS Code configurations, the imports of embedders and the groups of released changelog entries. The project applies these rules for the decision:

- Prose writes "Visual Studio Code (VS Code)" at the first mention on a page, and "VS Code" after it.
- Prose writes the key, the module and the executable only as code spans. The project dictionary has `vscode` and `vsc` as synonyms of VS Code, so `lint-docs` finds them in plain prose.
- Titles use the form `<name> for Visual Studio Code`, for example "The `vscode` bridge for Visual Studio Code".
- The trademark notice is in `README.md`, in `bridges/vscode/README.md`, in the doc comment of `bridges/vscode/vscode.zig` and in the footer of this wiki.

The notice has this text:

> Visual Studio Code and VS Code are trademarks of Microsoft Corporation. This project has no affiliation with Microsoft, and Microsoft does not endorse it.

This record is not legal advice.

## References

1. <a name="ref-1"></a> [ZIG-0.16-RELNOTES](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#zig-016-relnotes): Zig 0.16.0 release notes.
2. <a name="ref-2"></a> [ZIG-BUILD-GUIDE](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#zig-build-guide): The build system of Zig.
3. <a name="ref-3"></a> [MCP-CHANGELOG-2025-11-25](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-changelog-2025-11-25): Key changes of revision 2025-11-25.
4. <a name="ref-4"></a> [VS Code issue 339276](https://github.com/microsoft/vscode/issues/339276): An array parameter without `items` blocks the tools of a server.
5. <a name="ref-5"></a> [MCP-EXT-APPS](https://github.com/ChristianPresley/zig-sdk/wiki/Bibliography#mcp-ext-apps): The MCP Apps extension.
6. <a name="ref-6"></a> [Visual Studio Code brand guidelines](https://code.visualstudio.com/brand): The brand page of VS Code, with the rules for the product name.
7. <a name="ref-7"></a> [Microsoft trademark guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks): The rules of Microsoft for the use of its trademarks.
