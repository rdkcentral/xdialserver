# Proposal

## Why

The XDial server (DIAL 2.2.1 server embedded by the XCast Thunder plugin) has no OpenSpec specification. Its behavior is only described in README.md and the code, which disagree in places. A spec of the current behavior gives a baseline for future changes.

## What Changes

- Add one as-built capability spec, `xdialserver`, describing the plugin-facing service API, the DIAL REST server, SSDP discovery, and the platform glue as the code behaves today.
- Record current code behavior where it differs from the README, without resolving the differences.
- No code changes.

## Capabilities

### New Capabilities
- `xdialserver`: Plugin boundary (service API, notifier callbacks, XCAST_2 event semantics) plus the DIAL REST and SSDP behavior exposed to cast clients.

### Modified Capabilities

## Impact

- Adds `openspec/specs/xdialserver/spec.md` after sync.
- No effect on code, build, or runtime.
