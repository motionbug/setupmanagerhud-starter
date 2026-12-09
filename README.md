# Setup Manager HUD

Real-time webhook dashboard for [Setup Manager](https://github.com/jamf/setup-manager).

> [!WARNING]
> **Version 2.0.0 requires authentication.** The dashboard, API and WebSocket
> return `503` until Cloudflare Access is configured (`CF_ACCESS_AUD` and
> `CF_ACCESS_TEAM_DOMAIN`). Webhooks keep working.
>
> **Upgrading from 1.x?** Set up Cloudflare Access *before* you run
> `npm run upgrade`. See [Upgrading to 2.0.0](docs/upgrading.md#upgrading-to-200).

**Turn on authentication as part of setup, not afterwards.** Public Worker URLs
get found and probed by internet-wide scanners, including automated and
AI-driven tools. The dashboard shows enrollment data (serial numbers, models,
macOS versions), so it should never be reachable without signing in.

## Quick Start

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/motionbug/setupmanagerhud-starter)

### 1. Generate A Webhook Token

Run this on your Mac before you open the Deploy Button:

```bash
openssl rand -hex 24
```

Save this token. You need the exact same value in Cloudflare and Setup Manager.
Cloudflare hides Worker secrets after they are saved.

### 2. Deploy To Cloudflare

When the Deploy Button opens Cloudflare, paste your generated token into the
required `WEBHOOK_TOKEN` secret field. This is the shared token that Setup
Manager must send with every webhook request.

The template includes `.dev.vars.example` so Cloudflare's Deploy Button shows
`WEBHOOK_TOKEN` during setup. `wrangler.toml` also declares this as a required
secret, so manual deploys fail clearly if the token has not been configured.

### 3. Save These Values

After Cloudflare deploys the Worker, save:

- `WEBHOOK_TOKEN`: the token you generated
- Dashboard URL: the Worker URL Cloudflare gives you
- Webhook URL: the same Worker URL with `/webhook` at the end

Example:

```text
Dashboard URL: https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev
Webhook URL:   https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/webhook
```

### 4. Turn On Cloudflare Access

Until you do this step, the dashboard returns `503 Dashboard access is not
configured`. That's expected: the Worker refuses to serve data without
authentication.

1. In Cloudflare Zero Trust, create an Access application for your Worker URL.
2. Add a **bypass** policy for the `/webhook` path so Setup Manager can still
   post events.
3. Set `CF_ACCESS_AUD` and `CF_ACCESS_TEAM_DOMAIN` on the Worker, then redeploy.

See [Getting Started, step 4](docs/getting-started.md#4-configure-cloudflare-access)
for the detailed steps.

Then sign in and check health:

```text
https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/api/health
```

The dashboard is ready when D1 and Durable Objects both show connected.

### 5. Configure Setup Manager

Add the webhook URL and token to your Setup Manager configuration plist. See
[Getting Started](docs/getting-started.md) for the full setup flow and
[Security](docs/security.md) for the complete plist example.

Cloudflare Access protects people viewing the dashboard; `WEBHOOK_TOKEN`
protects the webhook. You need both. One doesn't replace the other.

## Dashboard Views

The dashboard opens in the **Active** view. Use **Disabled** for test, demo, or
noise enrollments that you want to hide from the main operational dashboard.
Disabled rows stay stored in D1 and can be enabled again later.

## Upgrading

When the dashboard shows that an update is available, update the Git repository
created for your deployment and push the change so Cloudflare rebuilds it. See
[Upgrading Setup Manager HUD](docs/upgrading.md) for the step-by-step guide.

## Local Development

```bash
npm install
npm run sync
cp .dev.vars.example .dev.vars   # includes ALLOW_UNAUTHENTICATED_DASHBOARD=true for local dev only
npm run dev
```

Never set `ALLOW_UNAUTHENTICATED_DASHBOARD` on a deployed Worker.

## Documentation

- [Getting Started](docs/getting-started.md)
- [Docs index](docs/README.md)
- [Configuration](docs/configuration.md)
- [Security](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Upgrading](docs/upgrading.md)

## License

[MIT](https://github.com/motionbug/setupmanagerHUD-npm/blob/main/LICENSE)
