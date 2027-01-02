# یک سال خرد | A Year of Wisdom
## Product and curriculum roadmap

**Purpose:** a bilingual, original 365-day practice in practical wisdom. Each daily session should take about 5–10 minutes and include a concise idea, a grounded reflection, a small exercise or action, and a question for private journaling.

**Editorial independence:** This project is not a translation, adaptation, or companion reproduction of *The Daily Stoic* by Ryan Holiday and Stephen Hanselman. Do not copy its wording, daily sequence, chapter structure, or exercises. Use independently developed material informed by broadly documented Stoic philosophy and public-domain primary texts. Attribute any direct quotation and verify its translation.

## Twelve-month curriculum map

| Month | Theme | Intended learning arc |
|---|---|---|
| 1 | Attention and choice | Notice what is happening; distinguish events from judgments; identify the next available choice. |
| 2 | Emotions and response | Name emotions without shame; create space before reacting; practise proportionate responses. |
| 3 | Values and character | Clarify personal principles; align small decisions with integrity, courage, fairness, and moderation. |
| 4 | Time and priorities | Face the limits of time; reduce distraction; give attention to what matters. |
| 5 | Change and uncertainty | Build flexibility; prepare without catastrophizing; respond constructively to what changes. |
| 6 | Difficulty and resilience | Meet setbacks with patience; separate pain from added interpretation; learn from friction. |
| 7 | Relationships and community | Practise listening, fairness, boundaries, gratitude, and responsibility to others. |
| 8 | Work and contribution | Focus on useful effort, craft, service, and sustainable commitments rather than applause. |
| 9 | Desire and enoughness | Examine impulses, comparison, consumption, and the difference between needs and wants. |
| 10 | Perspective and humility | Widen perspective, question certainty, accept correction, and remember our place in a larger whole. |
| 11 | Reflection and self-leadership | Review habits, learn from mistakes, make deliberate commitments, and practise self-honesty. |
| 12 | Integration and renewal | Connect the practices, design a personal philosophy of action, and prepare to begin again. |

## Daily content standard

Every day must have:
1. A distinct title in Persian and English.
2. An original central idea, expressed plainly and without presenting a modern paraphrase as an ancient quotation.
3. A short reflection that adds nuance rather than repeating the title.
4. A practical exercise that can genuinely be completed in 5–10 minutes.
5. One small action to try in ordinary life.
6. One open journaling question.
7. Natural English that preserves the meaning and tone of the Persian without literal, awkward translation.

Avoid repetitive templates disguised by changed titles. Vary the practices: observation, writing, rehearsal, conversation, prioritization, mindful pause, perspective-taking, and review. Do not moralize, promise emotional cures, or imply that every hardship is controllable.

## Delivery and quality gates

- Implement and review content in batches of 7–14 days.
- Mark a day complete only when both languages and all daily elements are present and reviewed.
- Keep a ledger of completed day ranges, pending ranges, and the latest verified commit.
- Before exposing a day in the interface, verify its data shape and both language variants.
- Test previous/next boundaries, day selection, Persian RTL and English LTR, note persistence, completion state, and small-screen layout after each integration.
- Keep private notes local unless an explicitly consented, secure sync feature is designed. Explain local storage and its device/browser limits.
- Preserve accessibility: semantic controls, visible focus, keyboard operation, readable contrast, and meaningful labels.
- Do not claim the full 365-day program or public deployment is complete until independently verified.

## Current verified baseline

- The app prototype contains original bilingual content for days 1–63 in Persian and English.
- The prototype includes language switching, day navigation within the available content, local journal notes, and local completion tracking.
- Days beyond the available content are intentionally locked; the interface does not wrap or present placeholder entries as finished content.
- Local browser storage is device/browser-specific; cloud synchronization is not currently provided.
- The live GitHub Pages deployment has not yet been verified from this ledger.

## Progress ledger

| Scope | Status |
|---|---|
| Days 1–7 | Complete: original bilingual entries integrated in the prototype |
| Days 8–14 | Complete: seven original bilingual entries integrated into the app; basic source-level checks passed |
| Days 15–21 | Complete: seven original bilingual entries integrated; month-two theme begins with emotional awareness and proportionate response |
| Days 22–28 | Complete: seven original bilingual entries integrated; values-and-character theme begins |
| Days 29–35 | Complete: seven original bilingual entries integrated; principles, honesty, courage, fairness, proportion, listening, and quiet commitment |
| Days 36–42 | Complete: seven original bilingual entries integrated |\n| Days 43–49 | Complete: seven original bilingual entries integrated |\n| Days 50–56 | Complete: seven original bilingual entries integrated; days 57–365 remain pending and locked |\n| Days 57–63 | Complete: seven original bilingual entries on listening, boundaries, gratitude, disagreement, asking for help, community contribution, and fair relationship review |
| 12-month curriculum map | Defined in this document |
| Accessibility and responsive QA | Ongoing; requires repeatable checks |
| Journal export/backup | JSON export and validated JSON restore implemented; browser-level failure-mode testing remains pending |
| Offline/PWA | Deferred until core content and reliability are stable |
| Live deployment verification | Pending |

**Latest completed increment (2026-12-26):** added original bilingual entries for days 8–14. Topics include separating facts from assumptions, widening perspective, observing thoughts, considered responses, distinguishing needs from wants, keeping a small promise, and a non-punitive weekly review. Updated the available-day counter and removed modulo-based content wrapping so a day can never silently display another day's entry. Commit: `9df28358d96d20f3446399095d3c2320a497c746`.

**Latest verified increment (2026-12-27):** added a bilingual JSON backup export for all locally stored journal entries, completion-day IDs, current day, schema version, and export timestamp. The export is initiated by the user from the journal panel; no notes are transmitted. Corrected the Persian and English preview notices to state that 14 days are available and removed an accidental non-English typo from the further-reading note. Source-level checks confirmed 14 bilingual day records, the export control, schema marker, and corrected preview text. Commits: `e2b0ff19a3a1bb412724ac50d40f6411046659b0`, `d249c8ba38a90d707b3bbd53bfaf171c78b05d26`.

**Latest completed increment (2026-12-27):** added seven original bilingual entries for days 15–21, opening the second monthly theme on emotions and responses. Topics: naming emotions, distinguishing intensity from instruction, attending to bodily state, examining fear, communicating hurt, patience with practice, and recognizing recurring triggers. The app now presents 21 prepared days. Primary background references consulted for general Stoic context: Epictetus, *The Enchiridion* (Project Gutenberg edition; public-domain-in-US notice) and the Stanford Encyclopedia of Philosophy overview. No passage was quoted or translated into app content; the daily writing is original. Source links: https://www.gutenberg.org/ebooks/45109 and https://plato.stanford.edu/entries/stoicism/. A subsequent syntax validation found an extra closing bracket in the day-data arrays; this was corrected. The complete embedded JavaScript now passes a parser check, and all 21 bilingual records are present.

**Latest completed increment (2026-12-28):** added seven original bilingual entries for days 22–28, beginning the values-and-character theme. Topics: values as a compass, honesty with oneself, everyday courage, fairness in judgment, proportionate response, active listening, and commitment without applause. Added JSON restore for app-generated backups with schema, app identifier, file-size, note-key, note-value, and completion-day validation. Restore merges completion state and notes, with imported note values replacing matching keys; the current day is restored only when available. Added `stoic365/README.md` documenting use, local-only storage, privacy limits, backup/restore behavior, and deployment verification. Commits: `ea00429dcbda1c440a83839c696ea63c8d29f195`, `906434f9bcabac13022fba6a43539cb56fff24fc`, `96ab104cddf7dbb9129f8a232c9fc1971003984e`.

**Next implementation increment:** improve storage access error handling and keyboard/accessibility states, then draft days 29–35. Browser-level interaction tests and live deployment verification remain outstanding.


**Latest completed increment (2026-12-29):** added seven original bilingual entries for days 29–35, continuing the values-and-character theme. Topics: personal principles, private honesty, everyday courage, fairness in judgment, proportionate response, active listening, and commitment without applause. Corrected stale preview text and practice-duration labels, added a visible keyboard focus treatment and a programmatic label for the journal field, and made malformed completion-state JSON fall back safely to an empty completion list. Corrected the restore note-key validation pattern so generated backup keys are matched as decimal day numbers. Source-level verification confirms 35 bilingual entries and the correct preview count. Commit sequence: `11921653fa1875f71f5db9b8da092a628cffddfb`, `ad17f7fff0f20a3ba396a180c4475dca686fb909`.

**Next implementation increment:** test restore/export and local-storage failure paths in a real browser; improve resilient storage handling and consider a month/day overview. Live Pages deployment remains unverified.


**Latest completed increment (2026-12-30):** added seven original bilingual entries for days 36–42, continuing the values-and-character theme. Topics: recognizing values in action, conflicts between values, responsibility without self-blame, asking for help, aligning words and actions, receiving feedback, and a weekly character review. Added a direct day-jump control limited to prepared entries, with Persian/English labels and a clear notice that days 43–365 are still being written. The day picker validates integer input and supports Enter; the app retains the previous/next boundary guards and does not wrap content. GitHub commit: `0500297eb4543197b90ac7383e74838cc33ef12d`. Source verification after commit confirmed 42 bilingual records, day 42 content, both language variants of the picker, locked-range notice, dynamic max, and absence of modulo wrapping. Browser interaction and Pages deployment are not verified in this run.
\n\n**Latest completed increment (2026-12-31):** added seven original bilingual entries for days 43–49. Topics: reflection into action, preparation without catastrophizing, flexibility, helping without controlling, respecting energy limits, peace with unfinished work, and reviewing plans without judging personal worth. Updated the day-jump input's initial maximum; the runtime also sets it from the available content count. Source-level checks confirmed 49 bilingual records and the prepared-day boundary. Browser interaction and live Pages deployment remain unverified. Commit: `5e0898532a08a213ab10f1b98aa53ec0b9b841f4`.\n

**Latest completed increment (2027-01-01):** added seven original bilingual entries for days 50–56, extending the resilience and difficulty theme. Topics: treating failure as information, staying with brief safe discomfort, restarting after interruption, making clear requests, everyday resilience, accompanying a difficult day, and reviewing lessons from difficulty. Updated the prepared-day input maximum and locked-range copy to day 57 onward, and corrected the preview notice to 56 days. GitHub commit: `d827fe5941485937166c2346928ac10af9cec392`. Source-level verification confirmed 56 bilingual day records and the new range labels. Browser interaction and live Pages deployment remain unverified.


**Latest completed increment (2027-01-02):** added seven original bilingual entries for days 57–63, beginning the relationships and community theme. Topics: listening before responding, healthy boundaries, specific gratitude, disagreement without hostility, timely help-seeking, contribution to shared spaces, and fair relationship review. Corrected stale Persian preview copy (35 days), stale locked-range copy (43 onward), and the Persian practice-duration label; updated both language preview counts and the initial day-jump maximum to 63. Commit: `7d95ab6c846dc53bafda841aa36314292abcd873`. Source-level verification is recorded below; browser interaction and live Pages deployment remain pending.

**Current next step:** add automated, repeatable browser checks for day navigation, language direction, storage/backup restore and mobile layout. Continue with days 64–70 only after reviewing the new batch for distinctness and completeness.
