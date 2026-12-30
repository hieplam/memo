---
title: "Why Claude Code turned off its to-do list, and why I left it off"
description: "I counted the checklists in 992 transcripts, followed one request line by line, and looked for the unfinished work after Claude Code summarized the conversation."
pubDatetime: 2026-12-29T01:00:00Z
lang: en
tags:
  - claude-code
  - llm-agents
  - context-engineering
multiLangKey: "claude-code-todo-list"
---

## Where did the list go?

Open Claude Code in the desktop app and I could follow along under the latest message, watching Claude tick things off. Start it from the terminal and I could wait the whole session without seeing a list.

I would have said the desktop app _always_ did this. Then I counted.

|                                 | Desktop | CLI |
| ------------------------------- | ------: | --: |
| Sessions                        |       8 | 116 |
| With at least one tool call     |       7 | 111 |
| Updated the desktop plan        |       4 |   0 |
| Called TaskCreate or TaskUpdate |       0 |  11 |
| Called Agent                    |       2 |  35 |

Those are **sessions**, so all 84 updates on desktop fit in that one little cell with a 4 in it. I scanned 992 transcripts (the files Claude Code keeps of the conversation) on my machine in December 2026, using v2.1.358. I grouped them by `entrypoint`, the field that says how the session started. These are just the two groups I wanted to compare. CLI means the command-line interface I use in the terminal.

A tool is something Claude can ask the app to do. Here is what I found when I lined up the instructions the app gave Claude with the tool it actually called.

```text
Desktop   "Task list (this app)"    mcp__ccd_turn__update_plan
CLI       "consider using ..."     TaskCreate / TaskUpdate
```

Desktop supplies an extra tool server (`ccd_turn`) and, in four sessions, instructions to use its list in place of Claude Code's. Editing files or running more than one command? Send the plan with the very first tool call. All four did. The other four lacked that paragraph and never called the tool. I don't know why the paragraph was missing.

The CLI has no such server. When its own list is available, the reminder is a suggestion Claude can ignore. That difference in instructions was enough to explain what I saw. I had been comparing two different lists.

## TL;DR

1. Newer models can keep track of several steps on their own, according to Anthropic. Describing the tools and reminding Claude to use them takes up space in the conversation.
2. I switched the tools back on. Claude finished my little experiment without touching them.
3. A list can survive on disk and still be missing from what Claude sees immediately after a long conversation gets summarized.

## What exactly did they turn off?

Say the second item has to wait for the first. Now mark the first one done. How much of the list do you have to send back?

```text
TodoWrite    [#1 completed, #2 pending]
TaskUpdate   #1 → completed
```

|              | TodoWrite                   | Tasks                                                     |
| ------------ | --------------------------- | --------------------------------------------------------- |
| Write        | Replace the whole list      | Create one or update by ID                                |
| Read         | No separate tool            | TaskGet, TaskList                                         |
| Fields       | content, status, activeForm | subject, description, activeForm, status, owner, metadata |
| Dependencies | None                        | addBlocks, addBlockedBy                                   |

I checked the new tools' inputs directly. The old column is from documentation and memory. I couldn't inspect TodoWrite. The numbers above are illustrative. With Tasks you can actually record that #2 is waiting for #1, give it an owner and [share the list on disk across sessions](https://x.com/trq212/status/2014480496013803643).

One naming trap explains the last row of my first table. `Agent`, once called `Task`, asks another agent to work. `TaskStop` stops background work. Neither is a tick on the checklist.

Here is the sequence I pieced together from the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md).

| Version | What changed                                                                                                                                                    |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.2.93  | Claude gets a to-do list.                                                                                                                                       |
| 2.1.16  | Tasks adds dependencies.                                                                                                                                        |
| 2.1.19  | `CLAUDE_CODE_ENABLE_TASKS=0` switches back to TodoWrite.                                                                                                        |
| 2.1.20  | A task can be deleted.                                                                                                                                          |
| 2.1.84  | TaskCreated lets code run when a task is created.                                                                                                               |
| 2.1.233 | Both lists default off on Opus 4.8, Sonnet 5, Fable 5, Mythos 5 and newer.                                                                                      |
| 2.1.268 | Default on for Claude 3.x, Opus 4.0 through 4.7, Sonnet 4.0 through 4.6 and Haiku 4.5.                                                                          |
| 2.1.354 | On December 21, moving the names sonnet and opusplan to Sonnet 5.6 in most Bedrock regions and on Claude Platform on AWS also switches the list off by default. |

## Two changes, two reasons

Imagine having to change the same thing in 20 places and stopping after five. That's the example Cat Wu gave for why the list existed in the first place, according to a [third-party transcript](https://podcastshelf.com/en/podcasts/lennys-podcast/how-anthropics-product-team-moves/transcript) I haven't checked against the audio.

```text
5 / 20     → reminder every five turns
#2 waits for #1 → information another agent can use
```

[Thariq Shihipar explains](https://claude.com/blog/seeing-like-an-agent) how the reminders eventually made Claude stick to a list when it should have changed course. Dependencies gave agents a way to coordinate. That explains the move from TodoWrite to Tasks.

For the later decision to leave **both** out, the [tools reference](https://code.claude.com/docs/en/tools-reference#task-tool-availability) gives the reason. Newer models can follow multi-step work unaided. Tool descriptions and reminders cost context, the limited space for everything the model can see at once. Background and cloud sessions still get the tools on any model.

That leaves the person watching. [One user](https://github.com/anthropics/claude-code/issues/93675) made the point I kept coming back to. Even if Claude knows where it is, how do **I** know?

## One request, two steps, how many lines?

I opened one of my transcripts. It's JSONL, one JSON record per line. Here are the line numbers with the contents stripped out and the bookkeeping skipped.

```text
11     user       prompt               promptId
40     assistant  thinking             tool_use
41     assistant  Bash                 tool_use
42     user       tool_result          same promptId
53-55             ↳ repeat 40-42
58     assistant  thinking             end_turn
59     assistant  text                 end_turn
60     system     turn_duration        durationMs 22104
```

Line 42 says `user`. I didn't type anything there. That's Claude Code handing back the result of the shell command Claude requested on line 41. Lines 40 and 41 even share a message ID. One decision, one tool call, one result. That's what I count as a **step**.

A **turn** here starts when I type on line 11 and lasts until Claude stops. The second step fits inside that same turn. Follow the opening `promptId` on the results. There's no status column on every line. Look for the assistant's `stop_reason` instead. With `tool_use` the loop continues, with `end_turn` it's over. Line 60 records how long it took.

Across my CLI files I counted 56,241 assistant records marked `tool_use`, 1,028 marked `end_turn` and 583 duration records. Count lines 58 and 59 as two turns and you've already doubled the answer for this example.

## What if I explicitly ask for the tools back?

I ran the same small job twice on Fable 5.2, without the interactive screen. Here are the command prefixes. I left out my prompt and excluded my user settings.

```sh
claude -p --setting-sources project,local
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude -p --setting-sources project,local
```

| My runs on v2.1.358  | A, unset | B, enabled |
| -------------------- | -------- | ---------- |
| Task tools available | 0        | 4          |
| TodoWrite available  | No       | No         |
| Checklist calls      | 0        | 0          |
| Bash calls           | 1        | 1          |
| Tests passed         | 13       | 13         |

Run A reported two turns. I kept that number separate from my way of grouping transcript lines above. What surprised me was how little there was to watch in B. Claude did the whole job in one shell call again.

In a CLI session with the flag on, I found the tool names in the initial instructions. The encouragement to use them for three or more steps was in the description of TaskCreate, plus a periodic [reminder](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts). **The switch makes the tools available.** Two runs of one small job tell me very little about how often Claude will pick them. The [Agent SDK guide](https://code.claude.com/docs/en/agent-sdk/todo-tracking) suggests opting in when your application reads the calls, for example to show progress.

## Where does unfinished work go when the conversation fills up?

Eventually the conversation takes up too much space. Claude Code makes a shorter account of it for the model to continue from. That's compaction. Here is the part of the summary template I went looking for in my copy of Claude Code.

```text
7. Pending Tasks
8. Current Work
9. Optional Next Step
```

I found 67 summaries following this pattern. What's left, what's in progress, what might come next. Item 9 even asks for the latest conversation to be quoted directly to keep the next step on course. Some summaries included task IDs in the heading for item 7.

With Tasks enabled there is a second way back to the list. Here's the timing I saw.

```text
compact  →  summary  →  ...  →  task_reminder
                                id, subject, description, status, blocks
```

The [interactive guide](https://code.claude.com/docs/en/interactive-mode#task-list) says tasks persist. The [table of what comes back](https://code.claude.com/docs/en/context-window#what-survives-compaction) says the plan written in plan mode gets read back from disk. The task list doesn't appear in that table.

That little `...` is why I care about the distinction. Across 59 compactions I found **zero** task reminders immediately after the boundary. They came later, on their usual schedule. Of 1,231 reminders in my CLI transcripts, 435 carried the whole list. Claude Code can put it right in front of the model without waiting for it to look on disk.

Users have reported [Claude saying the list was empty while the files were still there](https://github.com/anthropics/claude-code/issues/25298) and [a reminder bringing back all 609 tasks](https://github.com/anthropics/claude-code/issues/103442). Those are user reports. My counts can't explain either incident.

**My inference** for a session without the tools or a separate plan file is that items 7 through 9 are doing the job of the list. Summarize a summary enough times and a detail might fall out. I didn't measure that loss. [One user reported losing decisions after 22 compactions](https://github.com/anthropics/claude-code/issues/115728).

## What I couldn't find

I found no published Anthropic evaluation behind 2.1.233, no measured rate of newer models choosing Tasks after opt-in, and no staff explanation of how the list gets put back or how far a session drifts over many compactions.

## Why I switched it off

There are two questions I want Claude to be able to answer after a summary. _What did we already decide?_ And _what's left?_ Here's how I handle the first.

```text
[decision]   ...
[dead-end]   ...
[constraint] ...
```

I ask Claude to leave one line for each decision, dead end or constraint. Compaction leaves the transcript file alone. So I have a small piece of code run whenever a session starts back up after compaction (a `SessionStart` hook matching `compact`). It reads those lines from the transcript and prints them into the new context. I also keep a `Compact instructions` section in my personal `CLAUDE.md` telling the summarizer what to keep.

Neither depends on the checklist. Only 11 of the 111 CLI sessions that used tools called TaskCreate or TaskUpdate, roughly 10%. That's my mix of sessions, including ones where the tools might have been unavailable. For my own use I turned off `CLAUDE_CODE_ENABLE_TODO_TOOLS` and saved the space for those decisions.

The second question still bothers me. A line saying we decided something tells me nothing about whether we finished it. I'm still relying on the summary for that. For longer work, [Anthropic's own experiment](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) kept progress notes and a feature list on disk, with a field for whether each feature passed.

That's the box I'd like to be able to check tomorrow.
