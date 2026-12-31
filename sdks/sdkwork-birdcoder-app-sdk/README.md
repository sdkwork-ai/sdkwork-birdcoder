# sdkwork-birdcoder-app-sdk

Domain: intelligence
Capability: BirdCoder System metadata
Package type: generated App SDK family
Status: active

This is the only BirdCoder-owned HTTP SDK family. Its authored OpenAPI contains
four read-only System operations for descriptor, health, route catalog, and
runtime metadata.

## Authority

- [OpenAPI](openapi/sdkwork-birdcoder-app-api.openapi.json)
- [SDK manifest](sdk-manifest.json)
- [Family component contract](specs/component.spec.json)

Backend API operations: **0**. Open API operations: **0**.

## Language Workspaces

- `sdkwork-birdcoder-app-sdk-typescript/`
- `sdkwork-birdcoder-app-sdk-rust/`

Generated code under each language workspace is derived output. Change the
route/OpenAPI authority and regenerate; do not hand-edit generated files.

## Ownership Boundary

This SDK intentionally contains no Project, Workspace, composition, Session,
runtime-binding, Skill, IM, Git, filesystem, terminal, sandbox, or document
business resource. Consumers use the generated SDK owned by the relevant
module. The BirdCoder gateway composing an owner route does not make that route
part of this SDK.

## Security

Protected operations use the application TokenManager and standard SDKWork
authentication flow. Consumers must not add manual auth headers or bypass the
generated transport.

## Verification

```bash
pnpm sdk:generate
pnpm check:sdk-family-standard
pnpm check:sdk-family-generated
```

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=512426dec51701967e944420b6feb595db483a5b018a6e5723cfaff97496a8bb template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork BirdCoder App API SDK |
| SDK family | `sdkwork-birdcoder-app-sdk` |
| SDK owner | `sdkwork-birdcoder` |
| API authority | `sdkwork-birdcoder-app-api` |
| Surface | `app-api` |
| API prefix | `/app/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `@sdkwork/birdcoder-app-sdk#createClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `system.descriptor` | `retrieve` | `GET /app/v3/api/system/descriptor` | dual-token | `system.descriptor.retrieve` | Get BirdCoder application descriptor |
| `system.health` | `retrieve` | `GET /app/v3/api/system/health` | dual-token | `system.health.retrieve` | Get BirdCoder application health |
| `system.routes` | `list` | `GET /app/v3/api/system/routes` | dual-token | `system.routes.list` | List unified API routes |
| `system.runtime` | `retrieve` | `GET /app/v3/api/system/runtime` | dual-token | `system.runtime.retrieve` | Get runtime metadata |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/birdcoder-app-sdk` | `npm install @sdkwork/birdcoder-app-sdk` | `sdkwork-birdcoder-app-sdk-typescript` | materialized |
| Rust | `sdkwork-birdcoder-app-sdk` | `cargo add sdkwork-birdcoder-app-sdk` | `sdkwork-birdcoder-app-sdk-rust` | materialized |

### Dependency SDKs

| Dependency workspace | Role | API authority | API prefix | Packages |
| --- | --- | --- | --- | --- |
| `sdkwork-iam-app-sdk` | appbase-app-capability | `sdkwork-iam-app-api` | `/app/v3/api` | rust: sdkwork-iam-app-sdk; typescript: @sdkwork/iam-app-sdk |
| `sdkwork-drive-app-sdk` | drive-app-capability | `sdkwork-drive-app-api` | `/app/v3/api` | rust: sdkwork-drive-app-sdk-generated-rust; typescript: @sdkwork/drive-app-sdk |
| `sdkwork-messaging-app-sdk` | messaging-app-capability | `sdkwork-messaging-app-api` | `/app/v3/api` | typescript: @sdkwork/messaging-app-sdk |
| `sdkwork-membership-app-sdk` | membership-app-capability | `sdkwork-membership-app-api` | `/app/v3/api/memberships` | typescript: @sdkwork/membership-app-sdk |
| `sdkwork-order-app-sdk` | order-app-capability | `sdkwork-order-app-api` | `/app/v3/api` | typescript: @sdkwork/order-app-sdk |
| `sdkwork-skills-app-sdk` | skills-app-capability | `sdkwork-skills-app-api` | `/app/v3/api` | typescript: @sdkwork/skills-app-sdk |
| `sdkwork-agents-app-sdk` | agents-app-capability | `sdkwork-agents-app-api` | `/app/v3/api` | typescript: @sdkwork/agents-app-sdk |
| `sdkwork-prompts-app-sdk` | prompts-app-capability | `sdkwork-prompts-app-api` | `/app/v3/api` | typescript: @sdkwork/prompts-app-sdk |
| `sdkwork-documents-app-sdk` | documents-app-capability | `sdkwork-documents-app-api` | `/app/v3/api` | typescript: @sdkwork/documents-app-sdk |

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [birdcoder-app-sdk-integration/SKILL.md](skills/birdcoder-app-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-birdcoder-app-sdk-typescript/generated/server-openapi/README.md`, `sdkwork-birdcoder-app-sdk-rust/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
