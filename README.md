# Agent Workbench ADK

The Agent Development Kit for [AI Agent Workbench](https://aws-agent-workbench.amplify.app). Build, test and package a **declarative** agent on your own machine, offline, with no AWS account and no dependencies (Node.js 22 or newer, standard library only).

**This repository only distributes the signed kit.** It is not the Workbench and contains none of its server code. The platform re-verifies everything you submit, and only an administrator approval deploys an agent.

## Get the kit
Download `workbench-adk-1.1.0.zip` from the [latest release](../../releases/latest).

| | |
|---|---|
| Version | 1.1.0 |
| Release classification | **CONTROLLED_BETA** (production-signed; full production-release status awaits an independent security review) |
| zip sha256 | `293529f2d46fabab400ed6c7e315390f7cf73d9729b15bdc5de5198901b34327` |
| Release-key fingerprint | `1998996cfe5dbacae4ff49cd79b12d39` |

## Verify before you trust it
The kit is signed with a key held in AWS KMS. Compare the fingerprint above **with the one shown on the Workbench site** (the BYOA > Agent Development Kit page), not only with this page; two independent places make a swapped download detectable.

```
unzip workbench-adk-1.1.0.zip
node workbench-adk/bin/aw.mjs kit verify --require-production --expect-key 1998996cfe5dbacae4ff49cd79b12d39
```
It must report that all files match the signed manifest, the signature status is `PRODUCTION_SIGNED`, and the signer is pinned. Also check the zip: `sha256sum workbench-adk-1.1.0.zip`.

## Start
```
node workbench-adk/bin/aw.mjs agent init my-agent --publisher my-publisher --sample supplier-evidence-investigator
cd my-agent
node ../workbench-adk/bin/aw.mjs agent validate && node ../workbench-adk/bin/aw.mjs agent test && node ../workbench-adk/bin/aw.mjs agent plan
```
The full command reference is in the kit's `README.md`; guides for AI coding assistants are in its `AGENTS.md`. Submitting needs a signed-in Workbench account and an enrolled signing key.

## Licence
MIT. No telemetry, no automatic update check, no automatic login.

## What is new in 1.1.0: bring your own model (optional, local)
`aw agent run ... --model-endpoint <url> --model <name> --model-key-env <VAR>` lets **your own** model (any OpenAI-compatible endpoint, a local Ollama on `http://localhost`, or Anthropic) add an advisory text after a run. Your key stays in the environment variable you name: never stored, never in a package, never sent to the Workbench. The answer is labelled `USER_MODEL` and cannot change a finding or an output. `--model-dry-run` shows exactly what would be sent. Without these flags nothing changes and nothing is sent anywhere.
