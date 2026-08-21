# Architecture

How the `bedrock` mixin kit wires a Claude Code sandbox to Amazon Bedrock. The
Amazon Bedrock API key never enters the sandbox: it stays in the host keychain
and the sbx **network proxy** injects it as a `Bearer` token only on outbound
requests to the Bedrock data-plane host.

![AWS Bedrock sbx kit architecture](images/architecture.png)

*High-resolution vector: [images/architecture.svg](images/architecture.svg).*

<details>
<summary>Mermaid source (schematic, editable)</summary>

```mermaid
flowchart LR
    subgraph HOST["Host machine"]
        CLI["sbx CLI<br/>sbx run --kit ."]
        KC["Host keychain<br/>secret: aws-bedrock<br/>(real API key)"]
        BIND["Credential binding<br/>aws-bedrock &rarr; bedrock-runtime.ap-southeast-2"]
        PROXY["Network proxy<br/>+ credential injection<br/>+ egress allowlist"]
    end

    subgraph VM["Sandbox microVM (isolated kernel)"]
        AGENT["Claude Code agent"]
        ENV["Kit env vars<br/>CLAUDE_CODE_USE_BEDROCK=1<br/>AWS_REGION=ap-southeast-2<br/>ANTHROPIC_DEFAULT_OPUS_MODEL=au.anthropic.claude-opus-5<br/>AWS_BEARER_TOKEN_BEDROCK=proxy-managed"]
    end

    subgraph AWS["AWS Bedrock &mdash; ap-southeast-2 (Sydney)"]
        RT["bedrock-runtime<br/>InvokeModel / InvokeModelWithResponseStream<br/>(data plane)"]
        CP["bedrock<br/>List/GetInferenceProfile<br/>(control plane)"]
        MODEL["au.anthropic.claude-opus-5<br/>AU geo inference profile<br/>Sydney / Melbourne"]
    end

    CLI -->|creates| VM
    AGENT --> ENV
    ENV -->|"HTTPS, Authorization: Bearer proxy-managed"| PROXY
    KC -.->|read at request time| PROXY
    BIND -.->|authorizes injection| PROXY
    PROXY ==>|"real key swapped in<br/>Authorization: Bearer «key»"| RT
    PROXY --> CP
    RT --> MODEL

    classDef secret fill:#ffe6e6,stroke:#c00,color:#000;
    classDef aws fill:#eef6ff,stroke:#0972d3,color:#000;
    class KC,BIND secret;
    class RT,CP,MODEL,AWS aws;
```

</details>

## Flow

1. **`sbx run --kit .`** creates an isolated microVM and applies the kit: env
   vars, the egress allowlist, and the `aws-bedrock` credential.
2. Inside the VM, `AWS_BEARER_TOKEN_BEDROCK` holds only the literal
   `proxy-managed` **sentinel** — never the real key. `CLAUDE_CODE_USE_BEDROCK=1`
   tells Claude Code to route to Bedrock instead of the Anthropic API.
3. Claude Code makes an HTTPS request to
   `bedrock-runtime.ap-southeast-2.amazonaws.com`. All sandbox traffic is forced
   through the host proxy.
4. The proxy checks the **egress allowlist** (only the two Bedrock hosts are
   permitted) and, authorized by the **credential binding**, reads the real key
   from the host keychain and rewrites the `Authorization` header to
   `Bearer <real key>` on the wire.
5. Bedrock serves the request via the **`au.anthropic.claude-opus-5`** AU geo
   inference profile — `ap-southeast-2` has no in-region on-demand profile for
   Opus 5, so the geo profile is required. Traffic stays within Australia.

## Security properties

- **Key isolation** — the API key lives in the host keychain; the VM only ever
  sees `proxy-managed`. It never appears in the sandbox filesystem, shell
  history, or `ps`.
- **Least-privilege egress** — default-deny; only `bedrock-runtime.*` (data
  plane) and `bedrock.*` (control plane) for `ap-southeast-2` are allowed.
- **No AWS SigV4 / SSO / CLI inside the sandbox** — auth is a single injected
  bearer token, so no long-lived AWS credentials are mounted.

## What this kit does *not* add

OpenAI and Anthropic (direct) are **already native** to the sandbox base agent
as built-in sbx services — a kit cannot redeclare them (the daemon rejects a
credential "defined in both" the agent and the kit). Use them directly with
`sbx secret set openai` / `sbx secret set anthropic`. This kit adds only
Bedrock, the one backend the base does not wire up.

> **Note on managed/governed hosts:** where an organization policy layer manages
> egress (default-deny at the org level), the kit's local allow rules for the
> Bedrock hosts may be held inactive ("corporate policy takes precedence over
> local allow rules"). In that case the two `*.ap-southeast-2.amazonaws.com`
> hosts must be added to the org allowlist for requests to leave the proxy.
