<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Dave's Anvil. Small tools for knowing when to believe an agent.">
</picture>

I'm Dave Kinziger. Getting an AI agent to do the work is the easy part. The hard part is knowing when to believe
it, before it merges code, changes a live config or cuts real material.

I've spent 15 years building and running cloud and identity systems. Outside work I run
[The Kingdom](https://davesanvil.io), a self-hosted lab where agents write code, look after infrastructure and
prepare 3D-printable parts. These are the pieces of it worth sharing.

## On the anvil

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/davesanvil/rattle-warden"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/davesanvil/rattle-warden/main/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/davesanvil/rattle-warden/main/assets/banner-light.svg" width="100%" alt="rattle-warden"></picture></a><br>
Shows a reviewer which lines of a change make a passing build mean less.
</td>
<td width="50%" valign="top">
<a href="https://github.com/davesanvil/coldanvil"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/davesanvil/coldanvil/main/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/davesanvil/coldanvil/main/assets/banner-light.svg" width="100%" alt="coldanvil"></picture></a><br>
Catches a coding agent that says it's done when the checks are stale or never ran.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/davesanvil/wardkey"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/davesanvil/wardkey/main/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/davesanvil/wardkey/main/assets/banner-light.svg" width="100%" alt="wardkey"></picture></a><br>
Lets a remote agent use the read-only MCP tools you picked, and nothing else.
</td>
<td valign="top">
<a href="https://github.com/davesanvil/datumlock"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/davesanvil/datumlock/main/assets/banner-dark.svg"><img src="https://raw.githubusercontent.com/davesanvil/datumlock/main/assets/banner-light.svg" width="100%" alt="datumlock"></picture></a><br>
Measures an <code>.stl</code> file and fails the part before you print it.
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/davesanvil/agent-governance-kit"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/davesanvil/agent-governance-kit/main/assets/banner-dark.png"><img src="https://raw.githubusercontent.com/davesanvil/agent-governance-kit/main/assets/banner-light.png" width="100%" alt="agent-governance-kit"></picture></a><br>
Reference code for reviews, reports and rollbacks you can trust.
</td>
<td valign="top">
<a href="https://github.com/davesanvil/proofforge"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/proofforge-dark.svg"><img src="assets/proofforge-light.svg" width="100%" alt="ProofForge"></picture></a><br>
A CAD workshop where an agent can't release a part that failed inspection.
</td>
</tr>
</table>

## House rules

I maintain everything here myself, and every extra moving part becomes a part that breaks at 2 AM.

1. **Code over prompts.** Asking a model to be careful fades by turn 40. A hook doesn't get tired.
2. **Unknown is never green.** A check that didn't run stays `not_run`. A write that timed out gets looked at before anyone retries it.
3. **Different eyes on frozen bytes.** A different model family does the review, and an edit after the tests ran means running them again.
4. **One file before five.** A config change before code, a cron line before a service, and a tested rollback before the first write.

The long version is [The Cold Anvil Charter](https://github.com/davesanvil/coldanvil/blob/main/CHARTER.md).

## Upstream field notes

- **OpenClaw** [#186981](https://github.com/openclaw/openclaw/issues/186981) and [#191119](https://github.com/openclaw/openclaw/issues/191119): a fixed 5 s reload cutoff that left orphaned index databases, and a 330 s gateway hang on shutdown.
- **llama.cpp** [#32353](https://github.com/ggml-org/llama.cpp/issues/32353): a Vulkan FlashAttention crash, reproduced on an RX 9070 XT across six controlled runs.
- **Antigravity CLI** [#1740](https://github.com/google-antigravity/antigravity-cli/issues/1740): MCP tools dropped without a message when their names pass 64 characters.

## Elsewhere

[davesanvil.io](https://davesanvil.io) · [The world, as a globe](https://davesanvil.io/world/) (press <kbd>B</kbd> for the blueprint) · [LinkedIn](https://www.linkedin.com/in/david-kinziger/)
