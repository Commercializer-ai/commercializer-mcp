---
name: run
description: Start a Commercializer multi-step workflow — pathway decision, submission checklist, competitor footprint, market entry, clinical evidence, patent whitespace, raise plan, company analysis and more — and walk each checkpoint with the person. Use when they ask for a full deliverable or say "run a workflow".
argument-hint: <workflow or goal>
---

Start and follow a Commercializer workflow.

1. Call `list_workflows` (no company profile required; pass optional `board` only if the person names a Canvas Studio board).
   Match what they asked to one workflow by its deliverable and steps; if two fit, name both in one line each and ask which.
2. Check its required intake inputs and ask only for missing required values (resolve company names with `resolve` first
   when company entities are needed).
3. Call `start_workflow`. If the person wants it to run on its own, pass `away: true` so Commercializer's agent answers
   the checkpoints. Otherwise call `get_workflow_run` every 15 seconds; when a step is `needs-input`, show its question
   and choices, and send the person's choice with `answer_checkpoint`. Report each step's headline as it saves.
4. When the run is `done`, give its link and every step's headline. Offer `start_watch` if it is worth monitoring daily or weekly.
