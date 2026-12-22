# hook-teams

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-teams?label=version&color=blue)](https://github.com/SemRels/hook-teams/releases/latest)
[![CI](https://github.com/SemRels/hook-teams/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-teams/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-teams)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-teams/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-teams)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-teams)](https://api.reuse.software/info/github.com/SemRels/hook-teams)

A [semrel](https://semrel.dev) plugin that sends release notifications to
Microsoft Teams via Incoming Webhooks.

## Installation

```sh
semrel plugin install @semrel/hook-teams
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-teams/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-teams:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-teams:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-teams/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-teams"
    phase: release
    args:
      webhook_url: "https://your-tenant.webhook.office.com/webhookb2/..."
      title: "🚀 New Release"        # optional
      theme_color: "0078D7"           # optional, hex without #
      mention: "user@example.com"     # optional, Teams user to @mention
      max_retries: "3"                # optional
      retry_delay: "2s"               # optional
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `webhook_url` | `SEMREL_PLUGIN_WEBHOOK_URL` | Required | Teams Incoming Webhook URL. Not required when `SEMREL_DRY_RUN` is set. | - |
| `title` | `SEMREL_PLUGIN_TITLE` | Optional | Notification title. | 🚀 New Release |
| `theme_color` | `SEMREL_PLUGIN_THEME_COLOR` | Optional | Card theme color as hex; a leading `#` is stripped. | `0078D7` |
| `mention` | `SEMREL_PLUGIN_MENTION` | Optional | Teams user email to @mention. | unset |
| `max_retries` | `SEMREL_PLUGIN_MAX_RETRIES` | Optional | Retries on transient network failures and HTTP 5xx responses. | `3` |
| `retry_delay` | `SEMREL_PLUGIN_RETRY_DELAY` | Optional | Delay between retry attempts. | `2s` |

## Retry behavior

The plugin retries transient failures caused by network errors or HTTP `5xx`
responses. HTTP `2xx` and `4xx` responses are not retried. Each retry attempt is
logged to standard error.

## Getting a Webhook URL

1. In Teams, go to the channel → **...** → **Connectors**
2. Search for **Incoming Webhook** → Configure
3. Copy the webhook URL

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-teams/
