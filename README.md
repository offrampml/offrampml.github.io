# offrampml.github.io

Landing page for **Offramp ML**: migrating teams off OpenAI fine-tunes (shut down Jan 14, 2027) to a small open model with a calibrated frontier fallback. Live at https://offrampml.github.io.

## How to run / edit
Static HTML, no build step. Edit `index.html`; `data/*.json` feeds live numbers (optional, e.g. `data/demo.json` sets the cascade split). GitHub Pages deploys `main` automatically.

## Intake
Every call to action links to a GitHub issue form: `.github/ISSUE_TEMPLATE/migration-check.yml`
(https://github.com/offrampml/offrampml.github.io/issues/new?template=migration-check.yml). New requests get the `migration-check` label, so open requests are at
https://github.com/offrampml/offrampml.github.io/issues?q=label%3Amigration-check. The form warns that issues are public and asks for no customer data.

The metric for this bet is the number of qualified migration-check issues. Someone must check that list every weekday and reply in the issue.

## Status and next steps
- Status (2026-12-15): page live; intake live once this change is merged; 0 requests so far.
- Next: outreach (drafts in the private `zwangab91/agency-finetune-service` repo under `docs/drafts/`) needs the owner's OK before anything is sent.
- Limitation: a GitHub account is needed to file the form. If teams ask for a private route, add an email address once a brand mailbox exists.
