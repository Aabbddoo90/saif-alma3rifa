# Saif Alma3rifa — Game Foundation (Draft)

> Status: Draft foundation for review. This document establishes a first playable direction; values can be tuned after playtesting.

## 1. Core identity

Saif Alma3rifa (قرصان المعرفة) is a competitive knowledge game. The pirate theme is its visual world and framing, not an adventure-game substitute for quiz competition. Players win by answering questions accurately and quickly, managing their battle resources, and progressing with their crew.

## 2. Core loop

1. Choose a quick match, friend match, or clan/crew match.
2. Enter a short timed quiz battle.
3. Earn battle gold and rating based on performance.
4. Spend gold on village improvements and cosmetic pirate-world customization.
5. Return to battle, climb the leaderboard, and play with friends.

## 3. First playable mode: Head-to-head quiz duel

- Two players compete in one match.
- A match consists of 3 rounds, each with 5 questions (15 total).
- Each question has 4 answer options and one correct answer.
- Default answer window: 12 seconds per question.
- Correct answer: 100 base points.
- Speed bonus: up to 50 points, decreasing smoothly with elapsed answer time.
- Incorrect answer or timeout: 0 points.
- No negative score in the initial prototype.
- The player with the highest total score wins.
- Tie-breaker: one sudden-death question; if still tied, the match is recorded as a draw.
- Both players see the same questions in the same order; server-authoritative timing and answer validation are required for online play.

## 4. Round pacing and presentation

- Round transition: brief 3-second countdown.
- Show the question, four large readable answer buttons, remaining time, round indicator, and both players' scores.
- Lock an answer after the first selection; prevent double-submit.
- Reveal the correct answer after both players answer or the timer ends.
- Keep animations short and purposeful; never obscure question text or controls.
- Mobile-first layout with touch targets and responsive landscape/portrait support.

## 5. Gold and rewards (initial proposal)

- Gold is an in-game progression currency, not cash.
- Award a small participation amount for completing a match, with a larger winner bonus.
- Rewards must be capped and validated server-side to prevent farming through repeated matches with the same account.
- Gold may be used for village upgrades and cosmetic items.
- No pay-to-win upgrade may change answer correctness, question time, or scoring in ranked battles.
- Exact reward amounts and economy prices remain to be balanced through tests.

## 6. Village progression

Village upgrades are visual/progression milestones. Initial upgrade tracks:
- Main Hall: represents player level.
- Knowledge Library: unlocks cosmetic themes or question-category milestones.
- Crew Dock: supports crew/clan identity.
- Decorations: cosmetic-only.

Upgrade costs and unlock pacing are TBD. Village progression must not provide competitive stat advantages.

## 7. Social and competition

- Friends list and direct friend challenges.
- Crews/clans with shared identity and crew leaderboard.
- Global leaderboard and seasonal ranking.
- Match history with score, result, and date.
- Initial prototype may use local mock data; online accounts, matchmaking, and anti-cheat come later.

## 8. Question content and integrity

- Question model: category, difficulty, prompt, four options, correct option, explanation (optional), language, and source/review status.
- Avoid ambiguous questions; each question must have one defensible correct answer.
- Randomize question selection and answer-option order where appropriate.
- Do not repeat a question within the same match.
- Prototype questions are sample content only; production requires a reviewed question bank and localization.

## 9. Anti-cheat requirements for online mode

- Server owns the question sequence, timer, scoring, match outcome, and gold award.
- Client must never submit its own score or reward amount.
- Validate answer IDs and one response per question.
- Rate-limit match creation and reward claims.
- Detect suspicious repeated opponent pairings and unusually fast answer patterns for review.
- Keep reconnect handling from granting extra time or duplicate rewards.

## 10. First prototype acceptance criteria

- A player can start a duel against a simple bot or second local player.
- A complete 15-question match runs from countdown to result screen.
- Timer, answer locking, score calculation, round transitions, and winner/draw logic work.
- Questions and answer choices remain readable on a phone in landscape orientation.
- No answer button overlaps the timer or question.
- Result screen displays score breakdown and a mock gold reward.
- A replay action starts a fresh match without stale state.

## 11. Deferred scope

Do not implement real-money payments, token systems, public matchmaking, live clans, production accounts, or a large content bank in the first prototype. Establish a smooth and reliable core duel first.
