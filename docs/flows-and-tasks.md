# The flows

Razor's numbered flows live in `flows/`. Most exercise the built binary through a public interface in a scratch home and check visible results or records. Some exercise the test harness itself.

Most model journeys use a stand-in; explicitly selected live-provider flows use separate sign-ins. The HTTP stand-in sends scripted replies over OpenAI's Responses API, Anthropic's Messages API and OpenAI-compatible chat. On the Claude route the real Agent SDK runs Claude Code against it via `[claude] base_url`. Other fixtures stand in for Antigravity's CLI, Apple's push service, live voice, a meeting recorder, and a phone or another server on the network (`flows/peer`).

The peer's `front` mode, which pairs devices and carries their requests to a plain listener, has no reader in this repository: the separate app repository's speed measurements (`scripts/perf-fixture.py`) run it as the proxy the phone pairs through. Search that repository before cutting a peer mode.

Run them with `scripts/flows.sh` and flow numbers or names ([Contributing](contributing.md#tests)).

## What they cover

Each flow file in the source checkout opens with its ledger entry, the single home for the standing journey or silent-failure rule it holds; `flows/README.md` gives the two reasons a flow may stay.
