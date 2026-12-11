# Universal Tool, Plugin Marketplace and Website Hub

## Manifest and invocation

`domain.ToolManifest` is the schema for `tools/<id>.yaml`. Import with `api_version: muweave.tool/v1`, a logical tool ID, `kind: capability_provider`, a protocol and named actions. `slots` advertise capabilities such as `image.generate`. Stage configuration selects the tool and action independently. Project manifests are loaded alongside the embedded starter catalog.

```yaml
api_version: muweave.tool/v1
kind: capability_provider
id: studio-renderer
name: Studio Renderer
protocol: http
slots: [image.generate]
base_url: https://renderer.example.org
credentials:
  inject_env:
    RENDER_KEY: cred://studio-renderer/default
actions:
  render:
    method: POST
    url: /frames
    headers:
      Authorization: Bearer cred://studio-renderer/default
    body_template:
      prompt: "{{.input.prompt}}"
    output_parse:
      format: json
      extract:
        image_url: $.url
```

| External protocol | Required target | Action behavior |
| --- | --- | --- |
| `cli` | `binary` | Expands argument templates, launches a child and parses stdout according to `output_parse`. |
| `http` | `base_url` or explicit action URLs | Renders method, headers and body. Actions can declare asynchronous status polling, output extraction and cost models. |
| `mcp` | `mcp_command` for stdio or `mcp_endpoint` for HTTP | Initializes JSON-RPC, lists tools and maps action names using `mcp_tool_name`. |
| `web_driver` | `driver_exec` and a compliant `session_policy` | Exchanges structured JSON with a local browser-driver process. Login and verification belong to the director. |

The native `builtin-director` supplies offline actions (upgraded in v0.4 to render layered illustrated cinema SVG keyframes, portraits, and animated I2V motion previews via `internal/engine/cinema_svg.go`). The invoker applies rate and concurrency limits, retry policy, circuit breaking, credential resolution, tracing and cost reporting around drivers. A dry-run checks the manifest and credential metadata and returns an estimate. A real invocation can incur provider charges.

## Mainstream provider quick-connect & 8-slot routing matrix (`internal/hub/providers_v04.go`)

MuWeave v0.4 ships `hub.SlotRouter` alongside an 18-provider quick-connect catalog (`builtin-director`, `openai`, `deepseek`, `claude`, `gemini`, `seedance`, `kling-api`, `runway`, `comfyui`, `elevenlabs`, `fishaudio`, `auctra`, `eikona`, `sonora`, `anatomia-v3`, `kling-web`, `jimeng-web`, `openai-compatible`) mapped to 8 canonical creative production slots:

`text.script`, `image.character`, `image.keyframe`, `video.i2v`, `audio.tts`, `audio.bgm`, `qc.audit`, `breakdown.analyze`.

- **One-Click Connect (Zero Plaintext Guarantee)**: `POST /api/v1/hub/providers/connect` and `muweave providers connect <id> --secret-stdin` store optional write-only secrets into the `0600` encrypted Vault, write `tools/<tool_id>.yaml` referencing logical `cred://...` pointers only (guarded against plaintext leaks before write), reload the registry, and return strictly redacted readiness status.
- **Creative Slot Routing**: `PUT /api/v1/hub/slot-routes`, `muweave providers routes --set <slot>=<tool_id>[:<model>]`, and MCP `provider_routes` atomically persist `.muweave/slot-routes.json` (`0600`) with automatic graceful fallback to `builtin-director` whenever a routed external tool lacks credentials or is offline. See [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md).

## Signed plugin marketplace (`internal/marketplace`)

MuWeave v0.3 ships a cryptographically verified local plugin marketplace backed by `<project>/.muweave/marketplace/` (`trust_store.json`, `installed.json`, `revocations.json`, `snapshots.json`, written atomically with mode `0600`) and wired directly to `hub.Registry.Reload` via `OnToolsChanged`.

- **Publisher Identity & Ed25519 Signatures**: Every `PluginPackage` carries a publisher ID, canonical SHA-256 `manifest_sha256` digest and Ed25519 `signature_b64`. `VerifyPackageSignature` checks publisher trust/non-revocation, constant-time manifest digest equality and Ed25519 signature validity before writing any file.
- **Strict Semver Pinning**: `Install` and `Upgrade` require explicit pinned `MAJOR.MINOR.PATCH` semver strings (`latest`, ranges and wildcards are rejected with `400 version_pin_required`).
- **Security & Compliance Gate**: `ValidatePackageSecurity` and `AuditDeclaredScopes` reject manifests containing plaintext secrets (across env, headers, URLs, args or YAML comments), undeclared `cred://` scopes or non-compliant `web_driver` session policies (requiring `require_human_login: true` and `on_challenge: "needs_human_action"`).
- **Atomic Upgrade Snapshots, Rollback & Revocation**: `Upgrade` writes a write-ahead snapshot before updating `tools/<tool_id>.yaml`; `Rollback` verifies snapshot digest, publisher trust and non-revocation before atomically restoring the previous manifest; `Revoke` deletes `tools/<tool_id>.yaml`, records the version in `revocations.json` and blocks re-installation or rollback (`409 plugin_revoked`).
- **Reference Catalog Across All 4 Protocols** (`1.0.0` and `1.1.0`, signed by `muweave-official`):
  - `cli`: `muweave/auctra-director` (`tool_id: auctra-director`)
  - `http`: `muweave/seedance-pro-http` (`tool_id: seedance-pro-http`)
  - `mcp`: `muweave/editroom-mcp` (`tool_id: editroom-mcp`)
  - `web_driver`: `muweave/kling-studio-web` (`tool_id: kling-studio-web`)

Surfaces:
- HTTP: `GET /api/v1/marketplace/plugins`, `POST /api/v1/marketplace/{install|upgrade|revoke|rollback}` (see [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md))
- CLI: `muweave plugin {list|install|upgrade|revoke|rollback|publishers}` (alias `muweave marketplace ...`)
- MCP: `plugin_list`, `plugin_install`, `plugin_upgrade`, `plugin_revoke`, `plugin_rollback`

## Discovery and import

`tool discover` checks the home-local `.yeisme/bin` directory and PATH for Auctra, Eikona, Sonora, Anatomia v3, Pinax and FFmpeg. Responses carry logical binary names and independent `detected` and `registered` flags. A version can be empty when the executable has no readable version metadata.

`POST /api/v1/tools`, `tool import` and MCP `tool_import` share these import modes:

- `manifest` accepts typed YAML or the individual wire fields. Validation happens before the registry writes project YAML.
- `http_curl` accepts a URL or tokenizes a cURL snippet. Supported options include method, headers, URL and JSON data. The importer handles authorization and API-key headers, accepts content negotiation headers, and replaces literal authentication values with broker references before persistence. Put the actual credential in the vault separately.
- `mcp_probe` initializes the HTTP MCP endpoint, issues `tools/list` and registers the returned names and input schemas. Probe errors are surfaced without server response bodies.

Use `POST /api/v1/tools/{id}/call` or `muweave call <id>.<action>` with `dry_run` for a preview. The response exposes status, latency, cost, outputs, artifact references and recovery hints.

## Website challenges and recovery

A web driver declares `require_human_login: true` and `on_challenge: needs_human_action`. Its request includes `protocol: muweave.webdriver/v1`, a trace ID, action, input, optional style IR and session policy. A login, CAPTCHA, 2FA or expired session can produce `needs_human_action` with a human-readable hint. The runner records the stage attempt and puts the run into `paused_human_action`.

After the director completes the requested step in the browser, resume by run ID. The endpoint also accepts an optional replacement tool for the paused units. Completed sibling stages and successful shots from a partially completed stage retain their checkpoints.

## Credentials, provisioning and rollback

`cred://provider/account` selects a secret. A `#base_url` suffix selects metadata, and `optional:` makes a missing binding optional. The broker enforces configured tool allowlists and (when multi-workspace auth is enabled) strict workspace ownership (`auth.CanAccessCredential`). Built-in secrets are encrypted using AES-256-GCM and an Argon2id-derived key. The vault supports a passphrase or local key file and writes encrypted records with mode 0600. Store public metadata only in the registry. The write-only HTTP endpoint returns the reference, source, revision and safe metadata.

The `credentialctl` bridge detects its executable and supports metadata lookup, tool execution with environment references and export to a supported target. The starter templates specify these destinations:

| Tool | Binding | Provision target |
| --- | --- | --- |
| Auctra | `openai/default`, its `base_url` metadata and optional `anthropic/default` | `~/.config/auctra/muweave.env` |
| Eikona | `eikona/default` and optional `base_url` | `yeisme-target://eikona/channel/default` |
| Sonora | `sonora/default` | `yeisme-target://sonora/provider/default` |

A file provision snapshots previous bytes, existence and permissions in an encrypted snapshot before replacing the target. Rollback restores those bytes or removes a newly created file. External bridge exports follow the target bridge’s behavior. A rollback request needs a local provision snapshot ID. See [RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md](RFC-OPEN-PLUGIN-WORKER-PROTOCOL.md).
