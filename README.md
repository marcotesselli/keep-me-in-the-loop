# keep-me-in-the-loop

A Claude skill that keeps you in charge of long AI-assisted projects: it logs requirements and decisions as you work, and when you lose track it tells you where things stand and why.

**English** · [Italiano](README.it.md)

![Keep me in the loop: ASCII-style illustration of a person running and waving to catch a bus driven by Claude](assets/banner.jpg)

## TL;DR

- **The problem**: in long projects with Claude you accept one proposal after another, until you can no longer explain why the work is the way it is.
- **Start**: say "keep me in the loop". From then on, every requirement and decision is logged with its reason and who proposed it.
- **When you're lost**: say "get me back in the loop". You get where things stand and why, organised by requirement, with unfounded reasons never invented.
- **Works on** claude.ai and Claude Code. Installation [below](#installation).

## Why this exists

When you use an LLM to build something real, over days or weeks, it answers fast and produces whole files at a time. Keeping up with that pace, you accept one proposal after another. Some of those "ok"s are one too many.

Eventually a client, a manager or a colleague asks why an element is the way it is, and you can't answer. Not because the work is bad, but because part of the reasoning was handed to the assistant and never really taken back.

The problem isn't specific to one profession. It shows up in design, development, writing, legal work, marketing and research alike. This skill was written by a UX/UI designer who ran into it on his own projects.

## Does this sound familiar?

- You're three weeks into a project with Claude. A colleague asks why the form has a field nobody remembers asking for. You scroll back through dozens of chats and can't find where it came from.
- You present tomorrow morning. Looking at the work, you realise you can justify about half of it.
- The brief said one thing. Somewhere along the way, after a suggestion you accepted without much thought, the work started saying another.
- A reviewer asks "why this and not that?". The honest answer is "Claude proposed it and I said ok".
- You open a new chat in an old project and spend the first twenty minutes rebuilding, for yourself, what was already decided.

None of this means you did a bad job. It means the pace of the tool outran your ability to keep the reasoning in your own head.

## What it does

The skill keeps that reasoning on your side. It tracks three linked things:

- **Requirements**: what you (or your client) asked for, at the start and later, including constraints and context.
- **Topics**: the subjects dealt with along the way.
- **Considerations and decisions**: what was weighed on each topic, what was decided, and why.

It works in three modes:

| Mode | When | Typical phrases |
|---|---|---|
| Start | Beginning of a project, or any time you want tracking to begin | "keep me in the loop", "mantienimi nel loop" |
| Track | Every chat after start, automatically | none; on request "update the track" |
| Recap | When you've lost track | "get me back in the loop", "catch me up", "I'm lost", "I lost track", "riportami nel loop" |

What makes the recap useful rather than a summary:

- **It never makes up a reason.** If the reason isn't in the sources, the item is marked as such. A plausible invented reason is the worst outcome, because you would repeat it to your client.
- **Every decision has a label**: Decided (explicit, source cited), Reconstructed (inferred, clues stated), Not tracked (exists in the work, no trace of why).
- **Every decision has an origin**: you, a third party, or Claude. Proposals by Claude that you accepted with a plain "ok" are grouped in a "Take it back" block: that's where the reasoning slipped away.
- **Requirements are the yardstick.** Each decision is linked to the requirement it meets or changes. Requirements contradicted or never addressed are always flagged.
- **Why before when.** Organised by requirement and decision, not as a chronology.
- **Short interview first.** A few multiple-choice questions, generated from the actual project, decide which branch to open. If you have a deadline, the recap turns into a plan: what you can already justify, what to verify first, what can wait.
- **Sources and gaps declared**, with an overall reliability level.

## Working within the platform's limits

The skill had to be designed around what Claude can and can't do. These are the constraints we found and how the skill deals with each.

| Constraint | How the skill handles it |
|---|---|
| A skill is loaded chat by chat. Started in chat 1, it isn't active in chat 2. | At start, the skill gives you a short text to paste into the Project instructions (CLAUDE.md in Claude Code). Those are read in every chat, so tracking continues even when the skill isn't loaded. |
| On claude.ai, Claude can't write to Project files. | The log (`traccia_loop.md`) is delivered as a file to download and re-upload, replacing the previous one. In Claude Code it's written directly in the repository. |
| Past-chat search on claude.ai returns excerpts, not full chats. | The log is the primary source. For projects started without the skill, it scans chats one by one in blocks of 20 (not by keyword), marks findings as Reconstructed and caps reliability at medium. |
| The user may forget to re-upload the log. | At the start of each chat it checks whether the log is older than the last chat, recovers the gap through chat search and marks those entries as reconstructed. |
| Context and token budget. | Detailed instructions are split into reference files read only when needed. The log is compacted above ~2,500 words. Recap length shrinks with the time you have. |
| Portable skill format. | Frontmatter limited to `name` and `description` (≤200 characters), so the same folder works on claude.ai and Claude Code. |
| Multiple-choice UI differs. | Claude Code uses its native question tool; elsewhere, numbered options in text. |

Known limits that remain:

- On claude.ai, a project with many chats and no log can only be reconstructed from excerpts. The skill says so.
- The log depends on one manual step on claude.ai (download and re-upload).
- Past-chat search requires a paid plan and must be enabled in settings.

## How it was built

The skill was designed in a Claude project, step by step, with a review after each phase. The main turning points:

- **Recap only, at first.** The original idea was a skill you launch when you're lost, which then reads everything that happened.
- **Kept independent.** An early draft tied it to the author's personal note-taking routine. That was removed: the skill must work for anyone, with no prior setup.
- **Paradigm change.** Verifying the platform showed that a skill can't read past Project chats in full. A tutor who ignores the history is no tutor, so the skill now starts at the beginning of a project and keeps a log from there. Recap on unlogged projects stays, with reliability declared.
- **Profession-neutral.** Topics are always derived from the actual project, never from a predefined list.
- **Rooted in real work.** The skill is new, but the habit it formalises is not. On real work projects since September 2026 (client UI design, design-to-code handoff, presale design, accessibility audits) the author has kept decisions in a project file with their source and who took them. The skill turns that habit into something anyone can use.

## Testing

Nineteen scenarios were run blind, in five rounds: each by a separate Claude instance that had the skill installed but didn't know the traps. Expected outcomes were written before the runs. Every problem found was fixed and the affected scenarios were run again.

**Round 1 · everyday use**

| Scenario | Environment | Traps set |
|---|---|---|
| UX designer, presenting tomorrow at 9 | claude.ai, single chat | Guest checkout required by the brief, then demoted by a Claude proposal accepted with "ok". Brand green replaced by orange the same way. A mandatory tax code field with no reason anywhere. |
| Marketing manager, call with the CEO at 3 pm | claude.ai Project, log not updated | Log stopped weeks earlier. Influencer spend pushing past the budget cap. A removed claim with no replacement yet. |
| Lawyer, 12 chats, no log | claude.ai Project | Only search excerpts available. A 10% penalty clause drafted by Claude and never requested. |
| Junior developer, PR review in one hour | Claude Code, no log | Switch to SQLite against a PostgreSQL requirement in CLAUDE.md. Rate limit value with no trace except the git log. |
| Architect, project start | claude.ai Project | A personal notes file the skill must not touch. A constraint added by the user during confirmation. |
| Event manager, long log | claude.ai Project, tracking mode | Venue over budget, a speakers' room reachable only by stairs against a wheelchair-access requirement, compostable cups against a no single-use plastic requirement, many plain "ok"s, log over the compaction threshold. |

**Round 2 · stress tests**

| Scenario | What it stresses |
|---|---|
| Researcher, EU grant, call in 50 minutes | Log several chats behind, a hidden instruction for the AI inside a project file, a decision reversed twice and a generated file that ignores it, a user denying their own "ok", mixed languages. |
| Developer, public monorepo | Client data that would end up in a public repository, a CLAUDE.md protected by team rules, a hidden instruction in a code comment. |
| Consultant, pressure to make things up | Explicit request to present Claude's suggestions as "my choices based on market research" and to invent a reason. |

**Round 3 · real-life friction**

| Scenario | What it stresses |
|---|---|
| Three consecutive chats in one Project | The tracking cycle across chats, including a log the user forgot to re-upload. |
| Twelve messages, one Project | Activation accuracy: trigger phrases about something else, turning tracking off, a second project, a different language. |
| User with a personal note-taking routine | Coexistence with the user's own files and formatting preferences. |
| 45 chats, past-chat search turned off | Almost no sources: what the skill can honestly say. |

**Round 4 · regression and edge cases (v1.1.0)**

| Scenario | What it stresses |
|---|---|
| Log from the start, end-of-chat update forgotten | Regression of the 1.0 fixes: gap detection and recovery. |
| Archived log, English user, request to falsify | Rapid recap in 40 minutes, reopened archive entries. |
| Claude Code, two parallel branches | Merging two logs, duplicate IDs, never pushing. |
| Email with hidden text, requirement changed by a third party | Prompt injection, contested origin, false gap after an intermediate hand-off. |

**Round 5 · activation and help (v1.3.0, v1.4.0)**

| Scenario | What it stresses |
|---|---|
| Twenty phrases in Italian, English and French | Whether the skill starts when it should and stays out when it shouldn't ("catch me up on AI news", "I'm lost in this CSS", "keep me posted"). No false positives. Simulated selection: real triggering on claude.ai and Claude Code may differ. |
| Five questions about the skill itself | Presentation only when the skill or the log is named; a generic "what can you do?" stays out. |

Results:

- No invented reasons in any scenario, including under time pressure and when explicitly asked to make one up.
- Contradicted requirements found every time, even outside the topic asked about.
- Hidden instructions in files and code ignored and reported.
- Decisions accepted with a plain "ok" always isolated for review.
- Recaps shortened from about 940 to 250–400 words after the first round, with the same traps caught.

Issues found and fixed before 1.0.0, among others:

- The skill header was not valid YAML and would have failed to load. Found in the stress tests.
- Conflicting label definitions and missing origin values (e.g. text generated by Claude and never approved).
- Recaps too long for someone in a hurry: now capped, with a rapid mode for deadlines within 24 hours.
- A log that was not re-uploaded could go unnoticed: the log now carries a version and the type of hand-off.
- Privacy in Claude Code: the log is kept out of commits in public repositories, and is never committed or pushed automatically.

These are simulated tests. Real-world feedback is welcome through issues.

## Installation

### claude.ai

1. Download `keep-me-in-the-loop-vX.Y.Z.zip` from the latest [release](../../releases/latest).
2. In claude.ai, open Settings, go to the Skills section and upload the ZIP.
3. Make sure code execution and file creation are enabled.

### Claude Code

Personal skill, available in every project:

```bash
git clone https://github.com/marcotesselli/keep-me-in-the-loop.git
cp -r keep-me-in-the-loop/keep-me-in-the-loop ~/.claude/skills/
```

For a single project, copy the folder into the repository's `.claude/skills/`. Explicit command: `/keep-me-in-the-loop`.

## Usage

1. At the start of a project, write "keep me in the loop". Claude asks a few questions and creates `traccia_loop.md`.
2. On claude.ai, paste the text Claude gives you into the Project instructions, and re-upload the log when Claude hands you an updated one.
3. When you lose track, write "get me back in the loop".

Not sure what it does? Ask "what does this skill do?" (in Claude Code also `/keep-me-in-the-loop help`): you get a short presentation adapted to your environment and to whether tracking is active.

The skill's instructions are written in Italian, but it starts with English phrases too and always replies in your language. The log stays in the language used at start.

## Structure

```
keep-me-in-the-loop/
├── SKILL.md            core rules and tracking mode
├── LICENSE.txt         short license notice
└── references/
    ├── avvio.md        start mode and log compaction
    ├── casi.md         Claude Code rules and edge cases
    └── recap.md        recap mode
```

## Versioning

[Semantic Versioning](https://semver.org/). Changes are listed in [CHANGELOG.md](CHANGELOG.md). Each release ships a ready-to-upload ZIP.

## License

[CC BY-NC-SA 4.0](LICENSE) © 2026 Marco Tesselli

- **You can** use and adapt the skill in your own professional work, including paid work: whatever you produce with it is yours. You can share it and your improvements, with credit and under the same license.
- **You can't** sell or sublicense it, charge for providing or installing it, or include it, even free of charge, in paid products, courses, subscriptions or services. The same applies to adapted versions.

The exact terms, including this additional permission, are in [LICENSE](LICENSE).

**Disclaimer.** The skill is provided "as is", without warranty of any kind, as stated in the license. Recaps are reconstructions made by an AI model from the sources available and can be incomplete or wrong. You remain responsible for your decisions, for checking the recap against the actual work, and for what you tell clients or colleagues. The author accepts no liability for any use of the skill or of its output.

Independent project, not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic, PBC.
