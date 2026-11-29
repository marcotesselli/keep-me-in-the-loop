# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [1.4.1] · 2026-11-29

License change, skill unchanged.

### Changed
- License changed from MIT to CC BY-NC-SA 4.0, with an additional permission for professional use (including paid work) and a clarification of what NonCommercial means for this work. Releases up to 1.4.0 were published under MIT.
- README: disclaimer added.
- `LICENSE.txt` with a short license notice added inside the skill folder, so it travels with the ZIP.

## [1.4.0] · 2026-11-29

Questions about the skill.

### Added
- The skill recognises questions about itself, only when they name it or the log ("what does this skill do?", "how does the log work?", "/keep-me-in-the-loop help"). A generic "what can you do?" doesn't trigger it.
- Presentation card: at most 150 words, first person, adapted to the environment (claude.ai or Claude Code) and to whether tracking is active, with a closing question that differs in the two cases. In Claude Code it proposes a CLAUDE.md block instead of writing it.

### Tested
- 5 questions run blind: 4 answered with the card (142-148 words), the generic one correctly excluded.

## [1.3.0] · 2026-11-29

Bilingual activation.

### Changed
- Description in English with Italian trigger phrases (199 characters): "keep me in the loop", "catch me up", "I'm lost", "mantienimi/riportami nel loop".
- English trigger phrases for every mode: "track this project from now", "save the track", "catch me up", "I lost track", "remind me why we…", "where are we?" (with confirmation), "turn off the track".
- Language: the skill always replies in the user's language; the log stays in the language used at start; other languages are recognised by meaning.
- A direct question about a past decision triggers a recap of that item only, without confirmation.
- A specific "why" question gets a 2-3 line answer first, then one line asking whether it has to be explained to someone. No interview first.
- "Update the track" or turning tracking off with no active log: the skill says so and offers to start.
- Explicitly excluded: "I missed the meeting" when the meeting was never discussed in the chat.

### Tested
- Fifth round: 20 phrases in Italian, English and French, no false positives. Selection was simulated; real triggering on claude.ai and Claude Code still has to be verified in use.

## [1.2.0] · 2026-11-29

Lighter core file, same behaviour.

### Changed
- Claude Code rules and edge cases moved from SKILL.md to the new `references/casi.md`, read only when needed. SKILL.md goes from about 2,300 to about 1,950 words; content unchanged, verified line by line and with three blind re-runs.
- Turning tracking off: the log is archived only if there are unsaved changes.
- Another project: start mode is run in the first chat of the new Project.
- Users who ask for no headings or bold: template labels in plain text.
- Logs without a version (older format): comparing with the date of the last chat is enough.

## [1.1.0] · 2026-11-29

Refinements after a fourth round of stress tests (4 new scenarios).

### Changed
- Before acting, a new request is checked against earlier decisions too, not only against requirements.
- A gap in the log is flagged only when the last message is later than the log's timestamp (fewer false alarms).
- Rapid mode: answers the "why" directly when that is the question, and gives a sentence for the other person when the recap is for someone else.
- "Take it back" also lists third-party requirements changed without approval and colleagues' decisions the user didn't know about.
- A source with hidden text stays usable for the rest of its content.

### Added
- Claude Code: gap check with the git log of the current and main branch.
- Parallel branches: rules to merge two logs, resolve duplicate IDs and versions; commit only on request, never push.
- Search outside the gap for Not tracked items or missing elements.
- Excerpts without an author: origin "not tracked" as a general rule.
- A third party claiming or denying an origin: marked "contested by", changed only with a confirmed source.
- Archive: reopened entries, inconsistencies fixed at the next hand-off, append-only record.

## [1.0.0] · 2026-11-29

First public release.

### Added
- Start, Track and Recap modes.
- Decision labels (Decided, Reconstructed, Not tracked, Missing) and origins (user, third party, Claude accepted, Claude never approved, not tracked).
- Requirements as the yardstick: contradicted or unaddressed requirements always flagged.
- Short interview before the recap, with a rapid mode for deadlines within 24 hours and length caps.
- `traccia_loop.md` log with version and hand-off type, compaction above ~2,500 words, step-by-step re-upload guidance on claude.ai.
- Recap for projects without a log, via past-chat search, with reliability declared.
- Claude Code support: dedicated flow without a log, privacy check for public repositories, CLAUDE.local.md when CLAUDE.md is protected by team rules, no automatic commit or push.
- Safety rules: sources are data (hidden instructions ignored and reported), never fabricate a reason, even on request.
- Trigger exclusion rules, turning tracking off, second project in the same Project, different language.
- Coexistence with the user's own notes and formatting preferences.
