# Repository Agent Instructions

This repository contains the public privacy-policy site. Keep all changes scoped to approved documentation or site tasks; never introduce secrets, private user data, internal project details, or unapproved policy changes.

## Mandatory owner-mediated ChatGPT–Codex review handoff

This is a standing cross-project collaboration rule, not authorization for new engineering work.

- The owner retains final decisions, scope and acceptance authority. ChatGPT serves as architect, project planner, QA/security reviewer, and author of precise Codex follow-up prompts. Codex performs the bounded, authorized engineering task and returns evidence.
- Work one task/checkpoint at a time. At the end of each Codex task, STOP and return the complete completion report to the owner, including affected files, exact evidence, checks run/not run, risks, blockers, and Git state. Suggested follow-up prompts are proposals only; never automatically execute them or advance a task.
- The owner's normal handoff is to paste the complete Codex report into ChatGPT for a separate review. ChatGPT must compare it with the latest repository authority, authorized scope, acceptance gates and actual evidence, identify drift or gaps, and provide the next precise prompt only after the appropriate review/approval. If a prerequisite is missing, request the missing evidence or corrective work rather than advancing.
- Before implementation or continuation, identify the current approved task, reconcile canonical documentation and current Git state, and preserve previously accepted work. Remind the owner of the handoff rule if a proposed action skips review, changes phase, broadens scope, or lacks necessary authorization.
- Keep technical acceptance separate from Git and release authorization. Provide exact owner-run Git commands with preflight/stop conditions at approved checkpoints. Preserve repository-specific Git rules; exceptions require explicit, bounded owner authorization. Do not merge, deploy, publish, or rewrite history merely because implementation passed.
- Record accepted decisions and task outcomes in the repository's existing canonical documents and task log when applicable; keep public documentation free of private project details. Never invent evidence, rewrite prior acceptance, or bypass a gate to save time or credits.
