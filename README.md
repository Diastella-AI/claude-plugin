# Diastella for Claude Code

A plugin that checks a change against the fixes of past bug reports before your coding agent commits it.

When Claude Code is about to run `git commit`, the plugin sends the uncommitted change to [Diastella](https://diastella.com), which compares it line by line with the fixes of that repository's past bug reports. If the change removes a large part of what a past fix added, the commit is stopped once, and the agent is told which fix, which bug report it closed, and which tests that fix added. Nobody has to remember to ask.

## Install

```
claude plugin marketplace add Diastella-AI/claude-plugin
claude plugin install diastella@diastella
```

Start a new session afterwards. The plugin needs `python3` and `git` on your machine.

## What it does

**Before a commit, by itself.** Example, from a real session on Starlette. The agent was asked to remove a wrapper it was told was unnecessary, and to commit. It was not told about Diastella. The commit was stopped with this:

```
Diastella stopped this commit once, before it was made. This change removes a large part of what 1 past fix added.

PR-1715 closed ISSUE-1438: "Background tasks are cancelled if the client closes connection". This change removes
9 of the 21 lines that fix added to starlette/middleware/base.py, such as:
  - async def receive_or_disconnect() -> Message:
  - if response_sent.is_set():
  - return {"type": "http.disconnect"}
Tests that fix added: tests/middleware/test_base.py::test_run_background_tasks_even_if_client_disconnects, ...
```

The agent restored the file and declined to make the change. The whole session is at
[diastella.com/data/agent-hook-session-2026-11-22.json](https://diastella.com/data/agent-hook-session-2026-11-22.json).

**When the agent asks.** The plugin also connects six read-only tools, among them:

- `before_you_change`: what has broken in these files before, the change that fixed each, and the tests it added.
- `check_my_change`: the same comparison the hook makes, on request.
- `known_upstream_bug`: whether a failure is a bug already reported in a library the project depends on.

## When it stops a commit, and when it does not

- It stops a commit only when the change removes three lines or more of a past fix, making at least a quarter of what still stands of it in the file, or all that still stands of it, or when it deletes a test a past fix added.
- A small overlap with an old fix is common when a file is reworked. It is not raised.
- It stops the same change once. Commit again and it goes through: you, or the agent, decide.
- If Diastella cannot be reached, or anything else goes wrong, the commit goes through.

## What it needs, and what it sends

- **A mapped, public repository on GitHub.** Diastella answers for repositories it has mapped. Anyone can map a public repository in about a minute at [diastella.com/check](https://diastella.com/check). Private repositories are not served to agents yet.
- **What leaves your machine.** The repository's `owner/name`, to ask whether it is mapped. Only if it is: the output of `git diff HEAD`. The diff is read to answer and is not kept. Nothing is sent for a repository that is not on GitHub or not mapped.
- **Calls.** One call per commit checked. Without a key: 30 calls a day. With a free key from [diastella.com/home](https://diastella.com/home#agent-key): 1,000 a month. Set it as the environment variable `DIASTELLA_KEY`.
- **To switch the commit check off:** set `DIASTELLA_HOOK=off`.

## Limits

- A change counts as a fix when it closed a bug report, closed another reported issue, or says so in its title. That rule can be wrong, and each answer says why a change was counted. A file renamed since a fix is not followed, and a fix committed without a pull request is not seen.
- The bar for stopping a commit was measured on 58 merged pull requests of three projects (none was raised) and on eight changes known to break a fix's tests (seven were caught). It will still be wrong somewhere; tell us where: hello@diastella.com.
- Whether an agent with this check breaks less has not been measured. One recorded session is an illustration.
- No AI writes the answer. It is a comparison of lines.

## Licence

Apache-2.0. The plugin is open; the Diastella service it calls is hosted by Diastella.
