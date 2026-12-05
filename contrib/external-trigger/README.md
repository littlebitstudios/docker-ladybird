# Triggering the Ladybird update check reliably

GitHub's `schedule` trigger is best-effort. Under load, GitHub delays or drops
scheduled runs, so the hourly cron in
`.github/workflows/check-ladybird-updates.yml` can go many hours (or longer)
without running. The workflow itself is fine; it just needs a reliable clock.

The workflow accepts `workflow_dispatch`, so any external scheduler can trigger
it over the GitHub API. Keep the existing `schedule` trigger as a fallback.

## One-time setup

1. Create a fine-grained personal access token:
   - Repository access: only `littlebitstudios/docker-ladybird`
   - Repository permissions: **Actions: Read and write**
2. Configure your scheduler to send this request every 15 minutes:

```sh
curl --fail-with-body -sS -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/littlebitstudios/docker-ladybird/actions/workflows/check-ladybird-updates.yml/dispatches \
  -d '{"ref":"master"}'
```

A `204 No Content` response means GitHub accepted the dispatch. The check
usually starts within seconds.

### cron-job.org

Create a job with:

- URL: `https://api.github.com/repos/littlebitstudios/docker-ladybird/actions/workflows/check-ladybird-updates.yml/dispatches`
- Method: `POST`
- Schedule: every 15 minutes
- Headers:
  - `Accept: application/vnd.github+json`
  - `Authorization: Bearer <token>`
- Body: `{"ref":"master"}`

### Cloudflare Worker

```js
export default {
  async scheduled(_event, env, ctx) {
    ctx.waitUntil(fetch(
      "https://api.github.com/repos/littlebitstudios/docker-ladybird/actions/workflows/check-ladybird-updates.yml/dispatches",
      {
        method: "POST",
        headers: {
          Accept: "application/vnd.github+json",
          Authorization: `Bearer ${env.GITHUB_TOKEN}`,
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ ref: "master" }),
      },
    ));
  },
};
```

Store the token with `wrangler secret put GITHUB_TOKEN` and add a `*/15 * * * *`
cron trigger in `wrangler.toml`.

## Manual/local use

With an authenticated `gh` CLI:

```sh
gh workflow run check-ladybird-updates.yml \
  --ref master \
  -R littlebitstudios/docker-ladybird
```

## Verify

```sh
gh run list -R littlebitstudios/docker-ladybird \
  --workflow check-ladybird-updates.yml \
  --event workflow_dispatch \
  --limit 5
```
