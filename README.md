# devops-webapp — VLE-3: End-to-End DevOps Automation

Static frontend automated with GitHub Actions (CI), Slack incoming webhooks (ChatOps),
and Netlify (CD / static hosting).

## Pipeline

```
git push  ──►  GitHub Actions (.github/workflows/ci.yml)
                 ├─ checkout
                 ├─ npm run build   → dist/
                 ├─ npm test        → node:test
                 ├─ upload dist/ artifact
                 └─ notify-slack.sh success|failure  ──►  #ci-cd-alerts
               │
               └─►  Netlify auto-deploy on commit  ──►  production URL
```

## Local run

```bash
npm run build   # writes dist/
npm test        # asserts dist/ is complete
```

No dependencies — build and test use the Node 20 standard library only.

## Configuration

| Where | Key | Value |
|---|---|---|
| GitHub repo secret | `SLACK_WEBHOOK_URL` | Slack incoming webhook for `#ci-cd-alerts` |
| Netlify | build command | `npm run build` |
| Netlify | publish dir | `dist` |

## Evidence for submission

| Rubric item | Artifact | Status |
|---|---|---|
| CI/CD pipeline runs on commit | Screenshot: Actions run, all steps green | _paste link/screenshot_ |
| Build logs & timestamps | Screenshot: expanded "Build project" + "Run tests" logs | _paste_ |
| ChatOps notification | Screenshot: `#ci-cd-alerts` message | _paste_ |
| Failure notification | Screenshot: red build → `:x: Build failure` in Slack | _paste_ |
| Deployment on Netlify | Live production URL | _paste_ |
| Netlify auto-update on commit | Screenshot: Netlify deploy log after a push | _paste_ |

### Reflection (viva prep)

- **CI** — every push builds and tests automatically, so a broken commit is caught in
  minutes instead of at release time.
- **CD** — Netlify rebuilds and publishes `dist/` on every commit to `main`; no manual
  upload step, which was problem #1 in the scenario.
- **ChatOps** — the pipeline posts status into the team channel, so developers learn about
  a red build without watching the Actions tab (problem #2).
- **Why a webhook and not a bot token** — an incoming webhook is single-channel and
  write-only, the least privilege needed to post build status.
