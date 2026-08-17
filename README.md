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

## Live URLs

| What | Where |
|---|---|
| Production site | https://devops-webapp-kinshuk-vle3.netlify.app |
| Repository | https://github.com/KinshukAgarwal/devops-webapp |
| Pipeline runs | https://github.com/KinshukAgarwal/devops-webapp/actions |
| Netlify deploys | https://app.netlify.com/projects/devops-webapp-kinshuk-vle3/deploys |
| Slack channel | `#ci-cd-alerts` in the `Devops` workspace |

## Evidence for submission

| Rubric item | Artifact | Where to capture |
|---|---|---|
| CI/CD pipeline runs on commit | Run `32053622384` — all steps green | Actions tab → "Update heading to verify end-to-end automation" |
| Build logs & timestamps | Same run, expand "Build project" and "Run tests" | `built dist/ (build id: a77faa6)`, `# pass 1 # fail 0` |
| ChatOps success notification | `✅ Build success` in `#ci-cd-alerts` | Slack channel |
| ChatOps failure notification | Run `32053668696` → `❌ Build failure` | Slack channel, red entry |
| Deployment on Netlify | `main@f599b40` marked **Published** | Netlify → Deploys |
| Netlify auto-update on commit | One production deploy per commit, four in a row | Netlify → Deploys list |

### Reflection (viva prep)

- **CI** — every push builds and tests automatically, so a broken commit is caught in
  minutes instead of at release time.
- **CD** — Netlify rebuilds and publishes `dist/` on every commit to `main`; no manual
  upload step, which was problem #1 in the scenario.
- **ChatOps** — the pipeline posts status into the team channel, so developers learn about
  a red build without watching the Actions tab (problem #2).
- **Why a webhook and not a bot token** — an incoming webhook is single-channel and
  write-only, the least privilege needed to post build status.
