# Restore handoff: the file matches, but the job still fails

A night shift has restored a Linux config file. Its contents match the approved copy. The scheduled job still reports `Permission denied`. You're taking over. What would you ask before anyone changes the file again?

Try this with a colleague, on paper, or with a chat assistant. It uses fictional evidence. You don't need a server, an account or a download.

## Your shift notes

The job runs as `orders`. The approved file belongs to `orders` and has mode `0600` (only the owner can read or write it). The restored file has the same mode. A colleague tested it as an administrator and could read it.

**Decide:** close the incident, make the file readable by everyone, or hold the handoff open? Name the missing fact.

<details>
<summary>Open the next shift note after you decide</summary>

The restored file belongs to `root`. With the ordinary Linux permissions in this exercise, `orders` can't read it. An administrator's successful check didn't test the job's access. Keep the incident open. Broadening access would expose a private file.

</details>

<details>
<summary>Compare your handoff with this one</summary>

> Hold. The bytes match, but the restored owner is wrong. The service owner must review the ownership correction against the approved record. Keep the mode private. After approval, test as `orders` in isolation and confirm the job produces the expected output before closing.

If the original ownership record is missing, report that gap instead of guessing. This exercise assumes ordinary permissions and accessible parent directories. A real system may have other access controls.

</details>

For a second case, open [the facilitator card](skills/restore-handoff/SKILL.md). Give it to a colleague or paste the text into a chat and ask for the restore handoff drill. It uses no tools. Don't share real configurations or incident details.

## Practice with files

We sell the [Agent Ops Starter Kit (€19)](https://itexpertio.gumroad.com/l/faymha?utm_source=github&utm_medium=readme&utm_campaign=restore_handoff). Its separate Bash 5 exercise on GNU/Linux rejects a damaged archive, restores a sample config in a temporary directory and compares the bytes. It doesn't test service-account ownership. Both handoff cases here are free.

Created with AI assistance by NlDev-hub.
