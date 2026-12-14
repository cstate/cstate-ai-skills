---
name: cstate-safe-deploy
description: Deploy with a check before, a check after and a rollback step that is stated before the deploy starts. Asks a human before a risky step. Use when the user asks you to deploy, release or ship to staging or production. Only for projects that use cState for monitoring or approvals.
---

# Deploy safely

A safe deploy has four parts: you know the system is healthy before, you know how to go back, a human approved the risky step, and you confirm the result after. If one part is missing, stop and tell the user.

Needs the cState CLI v7: `npm install -g github:cstate/cstate-cli#v7`. See the `cstate-cli` skill. With no cState Monitor server (`CSTATE_URL` not set), skip the `cstate` commands: ask the user in the chat before every risky step and tell them whom to page.

## When to use

- The user asks you to deploy, release or roll out a change.
- A pipeline step needs a manual trigger.

Use the deploy command that the project documents (README, Makefile, CI configuration, runbook). If you cannot find it, ask. Do not invent one.

## Steps

1. Pre-check. All of these must pass:

   - The working tree is clean and the commit to deploy is the one the user means. Show the commit id and its title.
   - The tests and the build for that commit passed in CI, or you ran the project's own check command and it passed.
   - Production is healthy now:

     ```sh
     cstate status
     ```

     If checks already fail, stop. Do not add a deploy to an open problem unless the user says the deploy is the fix.

2. State the rollback before you start. Write the exact step that returns to the current version: the previous release id or commit, and the command or pipeline action. Check for changes that a rollback does not undo, such as a database migration, a deleted column or a changed queue format. If there is no safe rollback, say so plainly.

3. Ask for approval. A deploy to production, a migration, and a change to infrastructure, DNS or secrets are risky steps. Follow the `cstate-ask-approval` skill. The apps show only the title, so name what is deployed and where in it, and show the command and rollback step in the chat:

   ```sh
   cstate ask "Deploy api 4f2c1a to production" --detail "Command: <deploy command>. Changes: 3 commits, 1 migration (adds a nullable column). Rollback: redeploy release 8e91b0; the migration is backward compatible." --agent "Claude Code" --wait
   ```

   Only exit code 0 is an approval. On any other exit code, do not deploy; tell the user.

4. Deploy with the documented command. Run exactly what the approval described. Watch the output to the end. If the command fails part way, stop and report; do not run it again and do not start the rollback without asking.

5. Post-check. Wait for the next monitor run, then:

   ```sh
   cstate status
   ```

   Also check the deployed version, a health endpoint and the error log for new errors. Compare with the pre-check.

6. Report: what was deployed, the result of both checks, and the rollback step that still applies. If the post-check fails, tell the user at once and propose the rollback; when production is down and nobody answers, use the `cstate-page-oncall` skill.

## Rules

- No approval, no production deploy. A denial is final; do not retry or work around it.
- A rollback is also a risky step. Ask before you run it, unless the approval already covered it.
- Never skip a failing test, a failing check or a hook to get a deploy through.
- Deploy one change at a time. Do not mix an unrelated change into an approved deploy.
- Put no secrets or tokens in an ask or a page.
