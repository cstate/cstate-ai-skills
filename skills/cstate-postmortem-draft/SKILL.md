---
name: cstate-postmortem-draft
description: Draft a blameless postmortem from an incident timeline. Use after an incident is resolved, when the user asks for a postmortem, an incident review or a root cause write-up. For incidents tracked on a cState status page or cState Monitor.
---

# Draft a postmortem

You write a draft from the facts that exist. People review it and decide the actions. The draft is blameless: it describes systems, signals and decisions, not who was at fault.

Needs the cState CLI v7: `npm install -g github:cstate/cstate-cli#v7`. See the `cstate-cli` skill. With no cState Monitor server (`CSTATE_URL` not set), skip the `cstate` commands: ask the user in the chat before every risky step and tell them whom to page.

## When to use

- An incident is resolved and the team wants a review document.
- The user gives you a timeline, a chat export, logs or a status page record and asks for a write-up.

Do not use it while the incident is still open. Use the `cstate-incident-first-response` skill then.

## Steps

1. Collect the sources. Ask the user for the timeline and for anything else that exists: the status page record, alert history, deploy log, the commits and pull requests of the fix. Read them; do not change them.

2. Build one timeline in UTC. Each line has a time, an event and its source. Where two sources disagree, keep both and mark the conflict. Where a time is missing, write "time unknown".

3. Write the draft with these sections, in this order:

   - **Summary**: three sentences at most. What broke, for whom, for how long.
   - **Impact**: affected services and users, start and end time, numbers that the sources give.
   - **Timeline**: the lines from step 2.
   - **Detection**: how the team learned about it, and how long after the start.
   - **Cause**: the chain of technical causes. Ask "why" until you reach a condition that a change can remove.
   - **What went well** and **What was hard**: facts from the sources.
   - **Actions**: one line each, with a proposed owner role and a way to check that it is done. Prefer actions that remove the cause or shorten detection.
   - **Open questions**: what the sources do not answer.

4. Check the draft against the sources. Every number and time must come from a source. Remove every sentence you cannot support, or move it to Open questions.

5. Save the draft where the project keeps postmortems; ask the user if you do not know the place. Tell the user it is a draft for review.

## Rules

- Blameless language. Write "the deploy script did not check the migration state", not "the engineer forgot to check". Use roles, not names, unless the user asks for names.
- Do not invent a cause. If the sources do not show it, write that the cause is not known and list what would show it.
- Do not publish the document, post it to a status page or send it to anyone. A public summary goes through the `cstate-post-update` skill and its approval.
- Do not create tickets or assign people. The actions are proposals until the team accepts them.
- Leave out secrets, tokens, customer names and personal data. Replace them with a description such as "an API key of the payment provider".
