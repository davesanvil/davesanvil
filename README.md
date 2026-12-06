# Dave Kinziger

Getting an AI agent to do the work is the easy part. The hard part is knowing when to believe it—before it merges code, changes a live config, or cuts real material.

I've spent 15 years building and running high-volume cloud and identity systems. Outside work, I run **[The Kingdom](https://davesanvil.io)**: a self-hosted multi-agent engineering lab spanning multiple harnesses and model families where agents write code, verify infrastructure, and prepare parametric CAD under mechanical gates instead of prompt wishes.

---

## On the anvil

Small, fail-closed tools pulled from the parts of the lab that held up in unattended runs:

| Project | What it does | Stack |
|---|---|---|
| **[`coldanvil`](https://github.com/davesanvil/coldanvil)** | Execution interlocks for Claude Code, Antigravity (`agy`), Codex, OpenClaw, and CI: frozen Merkle digests, cross-family review gates, first-hand check receipts, and reconcile-first rollback. | Rust · TS · Python |
| **[`wardkey`](https://github.com/davesanvil/wardkey)** | Zero-bloat Streamable-HTTP MCP airlock + multi-harness plugin doctor: `readOnlyHint` filtering, egress secret scrubbing, `64`-char tool-name checks, and non-TTY SSH shell guards. | Python (stdlib) |
| **[`datumlock`](https://github.com/davesanvil/datumlock)** | Geometry gates for AI-assisted CAD: `0.000 mm` mating-zone locks verified against raw `.stl` bytes in Blender Geometry Nodes + `10x` `cm`/`mm` scale, modeled-thread, and `M8–M48` clearance checks for Autodesk Fusion. | Python · Blender · Fusion |
| **[`agent-governance-kit`](https://github.com/davesanvil/agent-governance-kit)** | Reusable fail-closed GitHub Actions & governance templates: pre-publish leak hygiene, secret scanning, and digest-pinned Android `.aab` release promotion. | GitHub Actions · Python · TS |

---

## House rules (*Ponytail*)

I maintain everything here myself, and every extra moving part becomes a part that breaks at 2 AM:

1. **Code over prompts.** Asking a model to "be careful" fades by turn 40. A `3 ms` exit-code `2` hook doesn't get tired.
2. **Unknown is never green.** Missing checks stay `not_run`. Stale telemetry flips to `unknown`. A timeout on a write reconciles live state before anyone retries.
3. **Different eyes on frozen bytes.** No model family approves its own work, and a 1-byte edit after `pytest` voids the pass.
4. **One file before five.** A config change before code, a cron line before a service, and a tested rollback before the first write.

Read the full version in **[The Cold Anvil Charter](https://davesanvil.io/charter/)**.

---

## Upstream field notes

When multi-agent or local-model plumbing breaks under real load, I isolate the reproducer first:

- **[`openclaw/openclaw#186981`](https://github.com/openclaw/openclaw/issues/186981) & [`#191119`](https://github.com/openclaw/openclaw/issues/191119)** *(credited in OpenClaw `v2026.11.1` & `v2026.11.7`)* — Root-caused the fixed `5 s` `memory-core-index` hot-reload cutoff leaving orphaned shadow DBs and the `330 s` `TimeoutStopSec` gateway hang across a 16-agent Linux `systemd` setup.
- **[`ggml-org/llama.cpp#32353`](https://github.com/ggml-org/llama.cpp/issues/32353)** — Controlled 6-row matrix isolating an RDNA4 (`RX 9070 XT`) `amdvlk64.dll` Vulkan FlashAttention crash at `6,893 t/s` (`pp512`).
- **[`google-antigravity/antigravity-cli#1740`](https://github.com/google-antigravity/antigravity-cli/issues/1740)** — Traced silent MCP tool drops to the `64`-char `mcp_<plugin>_<server>_<tool>` regex limit in `mcp_client_session_instance.go`.

---

## Around the Kingdom

- **Map & Turning World:** **[davesanvil.io](https://davesanvil.io)** · **[`/world/`](https://davesanvil.io/world/)** *(zero-library WebGL2 globe; press `B` for cyanotype Blueprint mode)*
- **Architecture & Numbers:** **[`/colophon/`](https://davesanvil.io/colophon/)** · **[`/display-case/`](https://davesanvil.io/display-case/)** · **[`/charter/`](https://davesanvil.io/charter/)**
- **Elsewhere:** **[LinkedIn](https://www.linkedin.com/in/david-kinziger/)**

*(If you're poking around `davesanvil.io` with DevTools open, check the `X-Anvil` response header.)*
