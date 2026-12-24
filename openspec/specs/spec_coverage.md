# Openspec Coverage Report

Date: 2026-12-24
Specs scanned: `openspec/specs/xdialserver/spec.md` (this report is not counted as a spec)
Code scanned: `server/**` (`.c`, `.cpp`, `.hpp`), 251 function/method definitions. `stubs/` (14 IARM/security stubs) is excluded as test scaffolding.
Method inventory was extracted with a pattern-based scan and matched to the spec's `## Covered Code` by file and method name, so counts can be off by a few entries.
Category scores below are a manual assessment against the rubric. Code coverage is computed.

## Total Score: 81.5 / 100 (previous run: 60.3)

| Category | Weight | Previous | Now |
|---|---|---|---|
| Code to Spec Coverage | 40 | 30.8 | 40.0 |
| Architecture HLA Specification | 10 | 7.5 | 9.5 |
| External Interface Specification | 10 | 7.0 | 8.5 |
| Security Specification | 10 | 4.5 | 7.0 |
| Versioning & Compatibility Specification | 10 | 5.0 | 7.5 |
| Conformance Testing Automation and Validation | 10 | 1.0 | 3.5 |
| Performance Specification | 10 | 4.5 | 5.5 |
| **Total** | **100** | **60.3** | **81.5** |

## Code to Spec Coverage: 40.0 / 40

| Sub-criterion | Weight | Result | Score |
|---|---|---|---|
| Reference Coverage | 20 | 251 of 251 methods (100%) listed in `## Covered Code` | 20.0 |
| Spec Existence | 10 | 1 of 1 referenced specs exist (100%) | 10.0 |
| Spec Completeness | 5 | 1 of 1 specs has Overview, Description, Requirements (100%) | 5.0 |
| No Orphaned Code | 5 | 251 of 251 methods covered (100%) | 5.0 |

- No `// Spec: <spec_name>` comments exist in the code, so the score comes only from `## Covered Code`.
- Previously 92 methods were orphaned. Each now maps to a requirement in the spec (see below).
- 19 methods have no caller in this repository. They are marked `(no callers in this repository)` in Covered Code and raised as an Open Query, because they may be plugin-facing API or dead code.

### Coverage by file

| File | Covered / Total | Before |
|---|---|---|
| server/gdialservice.cpp | 38 / 38 | 35 / 38 |
| server/gdial-rest.c | 42 / 42 | 21 / 42 |
| server/gdial-ssdp.c | 8 / 8 | 8 / 8 |
| server/gdial-shield.c | 10 / 10 | 5 / 10 |
| server/gdial-app.c | 30 / 30 | 11 / 30 |
| server/gdial-util.c | 7 / 7 | 0 / 7 |
| server/gdialserver_ut.cpp | 14 / 14 | 12 / 14 |
| server/plat/gdial.cpp | 41 / 41 | 37 / 41 |
| server/plat/gdial-plat-app.c | 32 / 32 | 16 / 32 |
| server/plat/gdial-plat-dev.c | 6 / 6 | 4 / 6 |
| server/plat/gdial-plat-util.c | 6 / 6 | 2 / 6 |
| server/plat/gdial_app_registry.c | 3 / 3 | 3 / 3 |
| server/plat/gdialappcache.cpp | 5 / 5 | 5 / 5 |
| server/plat/gdialappcache.hpp | 3 / 3 | 0 / 3 |
| server/plat/gdialobjCacheHelper.hpp | 6 / 6 | 0 / 6 |
| **Total** | **251 / 251** | **159 / 251** |

### How the orphaned methods were resolved

Instead of only listing the methods, the spec gained 20 requirements (now 56) that describe the behavior those methods implement:

| Previously orphaned area | New requirement |
|---|---|
| `gdial-util.c` helpers | Additional data text format; Printable text definition |
| `gdial-app.c` instance lifecycle and properties | Application instance tracking; Launch payload retention |
| `gdial-app.c` additional data files | Additional data persistence |
| `gdial-app.c` version comparison | Client version comparison |
| `gdial-app.c` forced shutdown, `gdial-rest.c` stop handling | Stop failure handling |
| `gdial-rest.c` error helpers and URI check | Error response conventions |
| `gdial-rest.c` object lifecycle, signals, test endpoint | REST server resources; REST server notifications; Test-build control endpoint |
| `gdial-shield.c` request bookkeeping | Connection tracking cleanup |
| `gdial-plat-app.c` async helpers and callback registration | Asynchronous platform operations; Post-launch state check; Update routing to service handlers |
| `gdial-plat-dev.c` | Power state and standby notifications |
| `gdial-plat-util.c` logging and interface lookup | Logging; Network interface lookup |
| `gdial.cpp` object construction and teardown | Platform initialization |
| `gdialappcache.hpp`, `gdialobjCacheHelper.hpp` | Application state cache entries |

## Architecture HLA Specification: 9.5 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of HLA spec | 3 | 3.0 | `## Architecture / Design` section exists |
| Clarity of diagrams | 3 | 2.5 | Component diagram now in the spec, plus `docs/overview.png`. The diagram is text-based |
| Component/module mapping | 2 | 2.0 | Diagram and bullets cover service, listeners, cache, registry, and platform glue |
| Traceability to code | 2 | 2.0 | New component-to-code table maps all 15 components to files |

## External Interface Specification: 8.5 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of interface spec | 3 | 3.0 | `## External Interfaces` plus REST, SSDP, and `dd.xml` requirements |
| Defined inputs/outputs | 3 | 2.5 | Service API, notifier events, entry type, error codes, and startup options are tabulated with types. The XCAST_2 JSON-RPC payloads live in the plugin |
| Documentation completeness | 2 | 1.5 | README differences are listed as open queries rather than resolved |
| Validation/examples | 2 | 1.5 | Request/response examples added. No interface tests |

## Security Specification: 7.0 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of security spec | 3 | 3.0 | `## Security` section exists |
| Threat model/analysis | 3 | 2.5 | Threat table with mitigations and residual risks added |
| Security requirements | 2 | 1.5 | Origin, loopback, payload, and key rules are specified. Residual risks remain: optional key, plain HTTP, payload and token logging |
| Validation/testing | 2 | 0.0 | No security tests |

## Versioning & Compatibility Specification: 7.5 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of versioning spec | 3 | 3.0 | `## Versioning & Compatibility` section exists |
| Versioning scheme defined | 3 | 2.0 | Build version 1.0 and DIAL protocol 2.2.1 stated. No policy for how the version changes |
| Backward/forward compatibility | 2 | 1.5 | Client version handling, dependency version selection, and the compatibility surface are stated |
| Migration/upgrade path | 2 | 1.0 | Identifier persistence across upgrade is described. No other migration steps exist |

## Conformance Testing Automation and Validation: 3.5 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of conformance tests | 3 | 1.5 | Manual procedures mapped to every requirement group, using the interactive harness. No automated tests |
| Test coverage | 3 | 0.5 | Procedures cover the requirement groups but have not been executed |
| Test documentation | 2 | 1.5 | How to run the harness and interpret results is documented. `tests/README.md` is still a placeholder |
| Validation results | 2 | 0.0 | None tracked |

## Performance Specification: 5.5 / 10

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of performance spec | 3 | 3.0 | `## Performance` section exists |
| Defined metrics | 3 | 2.5 | Table of limits, delays, timeouts, and sizes. No latency or throughput targets |
| Test coverage | 2 | 0.0 | None |
| Results and validation | 2 | 0.0 | None |

## Missing or Mismatched Specs
- No missing specs. The only spec, `xdialserver`, exists and has all required sections.
- No spec covers the startup and deployment scripts under `server/plat/scripts/`, which are outside the spec's scope.
- The XCAST_2 methods in the README live in the Thunder plugin outside this repository and are not specified.
- The README and code still differ on states, error mapping, and `allowStop`. These are recorded as Open Queries in the spec.

## Orphaned Code
None. All 251 methods are mapped. Methods without a caller in this repository are listed under Covered Code and in the Open Queries.

## Remaining Gaps (largest score losses)
1. Conformance testing (3.5 / 10): no automated tests, no recorded results.
2. Performance (5.5 / 10): no latency or throughput targets, no measurements.
3. Security (7.0 / 10): no security tests. Residual risks in logging and the optional system key.
4. Versioning (7.5 / 10): no policy for changing the component version.
5. External interfaces (8.5 / 10): no automated interface tests.

## Suggestions for Improvement
1. Automate the manual conformance procedures against a running harness and record results. This is the largest remaining gain, up to 6.5 points.
2. Add latency and throughput targets and measure them: up to 4.5 points.
3. Add tests for origin, loopback, payload, and system key rules, and decide on redacting payloads and the security token in logs.
4. Decide whether the methods marked `(no callers in this repository)` are plugin-facing API or dead code, and remove the dead ones.
5. Add `// Spec: xdialserver` comments to code files for a second traceability signal.
6. Resolve the README/code differences listed in the spec's Open Queries.
