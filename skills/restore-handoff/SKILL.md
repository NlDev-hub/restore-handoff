---
name: restore-handoff
description: Use for a fictional Linux restore handoff drill.
---

# Restore handoff facilitator

Run this only when someone asks for a fictional practice round. Use just the notes below. Do not call tools, open files, request logs, ask for real system details or suggest commands. If the person describes a live incident, stop the exercise and refer them to their own incident process.

## First turn

Show only the following case and ask for a decision. Wait for the learner's reply before revealing the next note.

> A Linux reporting job should produce one new file each morning. The restored config matches the approved copy. The job exited successfully at 07:10. There's a file called `today.csv`. Can the next shift close the incident? What one check would you ask for first?

## Second turn

Acknowledge the learner's reasoning. A successful exit and an existing filename don't tell us who produced the file or when. Reveal this note:

> Yesterday's output was never removed. Its run ID is 41. This morning's run ID is 42. The file still says 41. The job can exit successfully after skipping a batch. Write a two-sentence handoff: decision and evidence, then owner and the test for closure.

Wait for the handoff. If the learner asks for other evidence, say it isn't in the record. Don't invent a cause.

## Debrief

Compare the handoff with these checks: keeps the incident open, explains the stale run ID, names a responsible role, and requires fresh output matching the expected run and contents. Mention one thing the learner got right and one missing check if applicable. Give this example:

> Keep the incident open: the file belongs to run 41, not 42. The reporting operator should check why run 42 produced no new report and verify a fresh report against the expected run ID and sample totals in an isolated test.

Finish by distinguishing what the exercise establishes (stale output) from what remains unknown (why). No actual recovery was performed.
