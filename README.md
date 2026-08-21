# sbx kit for AWS Bedrock

A standalone [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) kit
(`kind: mixin`, **Schema v2**) that gives the Claude Code sandbox agent access to
**Amazon Bedrock** — Anthropic models served through AWS — authenticated with an
**Amazon Bedrock API key**. The key is **proxy-managed**: it never enters the
sandbox. You store it once on the host and the sbx proxy injects it as a
`Bearer` token only on outbound requests to the Bedrock data-plane host.

Claude Code speaks to Bedrock natively (`CLAUDE_CODE_USE_BEDROCK=1`), so the
kit's whole job is to: set that flag and the region/model, allow the two Bedrock
hosts through the sandbox firewall, and inject the API key at the proxy. No AWS
SSO, no AWS CLI, no SigV4 signing inside the sandbox.

> **Scope:** this kit adds **only** Bedrock. OpenAI and Anthropic (direct) are
> already built-in sbx services on the base agent — a kit cannot redeclare them
> (the daemon rejects a credential *"defined in both"* the agent and the kit),
> and it doesn't need to: just `sbx secret set openai` / `sbx secret set
> anthropic`. Bedrock is the one backend the base does not wire up.

## Architecture

The security posture rests on one idea: **the API key never enters the sandbox**.
You store it once on the host; the **sbx proxy** is the only component that holds
the real key and rewrites the `Authorization` header to `Bearer <real key>` on
requests to `bedrock-runtime.ap-southeast-2.amazonaws.com`. Inside the container
`AWS_BEARER_TOKEN_BEDROCK` only ever holds the literal `proxy-managed` sentinel,
and the sandbox firewall lets nothing out except the two Bedrock hosts.

![AWS Bedrock sbx kit architecture](images/architecture.png)

Full walk-through and the editable vector/Mermaid source: **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## What the kit configures

| Piece | Value |
|-------|-------|
| Region | `ap-southeast-2` (Sydney) |
| Model (opus alias) | `au.anthropic.claude-opus-5` — AU geo cross-region inference profile |
| Credential | `aws-bedrock` → `AWS_BEARER_TOKEN_BEDROCK`, injected as `Authorization: Bearer <key>` |
| Egress allow | `bedrock-runtime.ap-southeast-2.amazonaws.com` (data plane), `bedrock.ap-southeast-2.amazonaws.com` (control plane) |
| Env | `CLAUDE_CODE_USE_BEDROCK=1`, `AWS_REGION=ap-southeast-2`, `ANTHROPIC_DEFAULT_OPUS_MODEL=au.anthropic.claude-opus-5` |

`au.anthropic.claude-opus-5` is pinned explicitly because `ap-southeast-2` has no
in-region on-demand profile for Opus 5, and Claude Code's own region→prefix
default (`apac.`) does not match an existing profile for this model — the AU geo
profile is required, not optional. Traffic stays within Australia (Sydney or
Melbourne).

## Prerequisites

- The [`sbx` CLI](https://docs.docker.com/ai/sandboxes/) (v0.38+ — Schema v2 is
  the default grammar).
- An AWS account with **Amazon Bedrock** enabled and the Anthropic models you
  need turned on (Bedrock console → Model catalog).
- An **Amazon Bedrock API key** (Bedrock console → API keys — long- or
  short-term). Its IAM principal must allow: `bedrock:InvokeModel`,
  `bedrock:InvokeModelWithResponseStream`, `bedrock:ListInferenceProfiles`,
  `bedrock:GetInferenceProfile`.

## Setup

1. **Enable the models** — Bedrock console → Model catalog → enable the Anthropic
   models you need in `ap-southeast-2`.

2. **Store the API key** on the host (it stays in the host keychain):

   ```bash
   sbx secret set aws-bedrock          # paste the Bedrock API key when prompted
   ```

3. **Authorize injection with a binding.** A stored secret alone is not injected —
   the proxy needs a binding for the regional data-plane host. Interactive
   `sbx run` offers to create it; or add it to `~/.config/sbx/credentials.yaml`:

   ```yaml
   bindings:
     aws-bedrock:
       apiKey:
         domains:
           - bedrock-runtime.ap-southeast-2.amazonaws.com
   ```

4. **Confirm the AU geo profile is enabled** in your account:

   ```bash
   aws bedrock list-inference-profiles --region ap-southeast-2
   ```

   Bedrock returns HTTP 400 for a disabled profile.

## Usage

Run Claude Code with the kit attached:

```bash
# From a local clone
sbx run claude --kit .

# Or straight from this repo
sbx run claude --kit git+https://github.com/ajeetraina/sbx-kits-aws-bedrock.git
```

Inside the sandbox, Claude Code is already pointed at Bedrock — nothing else to
set. Verify the wiring:

```bash
sbx exec <sandbox> env | grep -E 'BEDROCK|AWS_REGION|ANTHROPIC_DEFAULT'
# AWS_BEARER_TOKEN_BEDROCK=proxy-managed   <- sentinel; real key stays on the host
# CLAUDE_CODE_USE_BEDROCK=1
# AWS_REGION=ap-southeast-2
# ANTHROPIC_DEFAULT_OPUS_MODEL=au.anthropic.claude-opus-5
```

## Validate

```bash
sbx kit validate .     # VALID
sbx kit inspect .      # Schema: v2 | Network: 2 allow | Credentials: 1
```

## Customizing the region / model

The kit targets Sydney by default. To use another region, change **all four**
region-bound values so they stay consistent: `AWS_REGION`, the two egress hosts
under `permissions.network.allow`, the credential `inject[].domain`, and the
binding domain — plus `ANTHROPIC_DEFAULT_OPUS_MODEL` to a profile that exists in
that region (check `aws bedrock list-inference-profiles --region <region>`).

## Note on managed / governed hosts

Where an organization policy layer manages egress (default-deny at the org
level), the kit's local allow rules for the Bedrock hosts may be held **inactive**
(*"corporate policy takes precedence over local allow rules"*). In that case the
two `*.ap-southeast-2.amazonaws.com` hosts must be added to the **org** allowlist
for requests to leave the proxy.

## License

Apache-2.0.
