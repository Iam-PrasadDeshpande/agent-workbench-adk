# Agent Workbench ADK

The Agent Development Kit for [AI Agent Workbench](https://aws-agent-workbench.amplify.app). Build, test and package a **declarative** agent on your own machine, offline, with no AWS account and no dependencies (Node.js 22 or newer, standard library only).

**This repository only distributes the signed kit.** It is not the Workbench and contains none of its server code. The platform re-verifies everything you submit, and only an administrator approval deploys an agent.

## Get the kit
Download `workbench-adk-1.0.1.zip` from the [latest release](../../releases/latest).

| | |
|---|---|
| Version | 1.0.1 |
| Release classification | **CONTROLLED_BETA** (production-signed; full production-release status awaits an independent security review) |
| zip sha256 | `22ea76d04f585c1b877646e2ae1afdeb67a0dc0d3d13c7c39d3be4190b0dc36c` |
| Release-key fingerprint | `1998996cfe5dbacae4ff49cd79b12d39` |

## Verify before you trust it
The kit is signed with a key held in AWS KMS. Compare the fingerprint above **with the one shown on the Workbench site** (the BYOA > Agent Development Kit page), not only with this page; two independent places make a swapped download detectable.

```
unzip workbench-adk-1.0.1.zip -d workbench-adk
node workbench-adk/bin/aw.mjs kit verify --require-production --expect-key 1998996cfe5dbacae4ff49cd79b12d39
```
It must report that all files match the signed manifest, the signature status is `PRODUCTION_SIGNED`, and the signer is pinned. Also check the zip: `sha256sum workbench-adk-1.0.1.zip`.

## Start
```
node workbench-adk/bin/aw.mjs agent init my-agent --publisher my-publisher --sample supplier-evidence-investigator
cd my-agent
node ../workbench-adk/bin/aw.mjs agent validate && node ../workbench-adk/bin/aw.mjs agent test && node ../workbench-adk/bin/aw.mjs agent plan
```
The full command reference is in the kit's `README.md`; guides for AI coding assistants are in its `AGENTS.md`. Submitting needs a signed-in Workbench account and an enrolled signing key.

## Licence
MIT. No telemetry, no automatic update check, no automatic login.
