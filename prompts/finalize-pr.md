---
description: Finalize PR
argument-hint: Extra instructions
---

# Finalize PR
Do a final pass on code changes before it becomes a PR based on skills guidance.
Do not actually open a PR, that is out of scope.

## Process
- Load the `code-comments` and `unit-tests` repo skills
- Fetch latest trunk branch from origin
- Read the diff consisting of existing commits and edited files (if any) against the trunk branch
- Evaluate the diff and make edits based on skills guidance
- Summarize the work done
- Ask if the user wished to make a new commit or fold changes into relevant existing commits, and do what's instructed

Extra instructions (if any): $@