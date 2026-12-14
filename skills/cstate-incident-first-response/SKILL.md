---
name: cstate-incident-first-response
description: Run the first 15 minutes of an incident. Confirm the impact, post a first status update, page the person on call when a human must act, and keep a timeline. Use when production is down or degrading, when a monitor fails, or when the user reports an outage. For projects that use cState.
---

# Incident first response

The first 15 minutes decide how an incident goes. Your job is to confirm what is broken, tell people, get a human when one is needed, and write down what happens. Do not try a fix that adds risk.

Needs the cState CLI v7: `npm install -g github:cstate/cstate-cli#v7`. See the `cstate-cli` skill. With no cState Monitor server (`CSTATE_URL` not set), skip the `cstate` commands: ask the user in the chat before every risky step and tell them whom to page.

## When to use

- A monitor fails, or the user says that something is down or slow.
- A deploy or migration just ran and errors started.

Do not use it for a planned maintenance window or for a problem that is already resolved. Use the `cstate-postmortem-draft` skill after the incident.

## Steps

1. Start a timeline. Create a file such as `incident-YYYY-MM-DD.md` in the place the project keeps incident notes; ask the user if you do not know it. Write one line per event: the UTC time, what you saw or did, and the source.

2. Confirm the impact with read-only checks. Change nothing in this step.

   ```sh
   cstate status
   ```

   Read the failed monitors. Then check the service yourself: a health endpoint, recent error logs, the last deploy. Write down what is affected, since when, and for whom. If nothing is wrong, say so and stop.

3. Decide if a human must act now. Page when production is down, when data is at risk, when there is a security problem, or when the next step is risky. Follow the `cstate-page-oncall` skill.

   ```sh
   cstate page "Checkout API returns 500 since 14:02 UTC" --detail "3 of 12 monitors fail. Last deploy 13:58 UTC. No action taken yet." --agent "Claude Code"
   ```

   Page once. An empty recipient list means nobody is on call: tell the user at once.

4. Post a first status update. Follow the `cstate-post-update` skill: write the draft, validate it, ask for approval, then create the record. The first update says what is affected and when the next update comes. It does not guess a cause or a recovery time.

5. Look for the cause with read-only steps: recent deploys, configuration changes, dependency status pages, logs. Add each finding to the timeline with its time.

6. Report to the user: the impact, who was paged, what was posted, what you found, and the safe options you see.

## Rules

- Do not restart, roll back, scale, delete or change configuration by yourself. Describe the step and use the `cstate-ask-approval` skill first. Only an approval lets you act.
- A page is not an approval. After you page, keep the system as it is and wait for a human.
- Write the timeline as you go. Do not rebuild it from memory later.
- State only what you checked. Mark a guess as a guess.
- Put no secrets, tokens or personal data in a page, a status update or the timeline.
