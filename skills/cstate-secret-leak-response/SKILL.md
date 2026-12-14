---
name: cstate-secret-leak-response
description: Respond when a key, token, password or other secret leaks, for example in a commit, a log, a chat message or a public page. Covers revoke, rotate, find every use, check the logs for misuse and record what happened. Use when the user reports a leaked credential or when you find one. Only for projects that use cState for approvals or paging.
---

# Respond to a leaked secret

A leaked secret stays leaked. Removing it from a file or from Git history does not make it safe again. The only fix is to revoke it and put a new one in its place. A human does the revoke and the rotation, or approves each step.

Needs the cState CLI v7: `npm install -g github:cstate/cstate-cli#v7`. See the `cstate-cli` skill. With no cState Monitor server (`CSTATE_URL` not set), skip the `cstate` commands: ask the user in the chat before every risky step and tell them whom to page.

## When to use

- A secret is in a commit, a pull request, a log, a ticket, a chat message, a screenshot or a public page.
- A secret scanner or a provider reports an exposed credential.
- You printed or read a secret by accident during your own work. Report that too.

## Steps

1. Tell the user at once: which secret (its name and where it is used, never its value), where it leaked, and since when if you can see it. If production is at risk and nobody answers, page with the `cstate-page-oncall` skill.

2. Find the scope with read-only steps. Which service issued the secret, what it can reach, and where the same value is used: search the repository, the deploy configuration and the CI settings for the variable name. List every place.

3. Revoke and rotate. This breaks every system that still uses the old value, so a human decides the order. Propose a plan: create the new secret, update each place from step 2, then revoke the old one; or revoke first when misuse is likely. Use the `cstate-ask-approval` skill before any step you run yourself, with the action and target in the title and the exact command in `--detail`. Put no secret value in either. Without an approval, give the user the steps and wait.

4. Confirm the old secret is dead. Ask the user to confirm in the provider's console, or make one harmless read-only request with the old value only if the user tells you to.

5. Check for misuse. Read the provider's access logs and the service logs for the exposure window: unknown addresses, unusual times, new resources, changed permissions. Report what you find and what you could not check.

6. Propose how to remove the leaked copy: delete the log line, edit the message, or replace the value in the file with a reference to the secret store. Do each only after the user or an approval says yes. Do not rewrite Git history or force-push unless the user asks and an approval covers it.

7. Record it. Write a short note where the project keeps security or incident notes: what leaked, the exposure window, what was rotated and when, what the logs showed, and what would prevent it (a secret scanner in CI, a pre-commit hook, a narrower scope).

## Rules

- Never write the secret value in a chat message, an ask, a page, a commit, a note or a status update. Name it; show at most its last four characters.
- Do not revoke, rotate, delete or change access by yourself. Each such step needs the user or an approval.
- Do not test the leaked secret against a live service to "see if it works" unless the user tells you to.
- Treat a secret as leaked when you are not sure. Rotation is cheap next to misuse.
- A denial is final; do not retry or work around it.
