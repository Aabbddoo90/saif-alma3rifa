# Saif Alma3rifa — Game Design Foundation

## Direction
Build an original Arabic-first knowledge competition game inspired by the gameplay category of the Google Play game “Qorsan Al-Maarefa” (Pirate of Knowledge), without copying its code, assets, branding, or exact content.

## Confirmed feature direction (match the reference game's gameplay category)
- Knowledge competition against online players in real time.
- Knowledge, speed, and strategic planning are core to matches.
- Daily and weekly competitive leaderboards.
- Gold and rewards.
- Village progression, including a castle and buildings/statues.
- Clans, treasure collection, tournaments, achievements, and player profiles.
- Suggestion flow for players to propose questions (with moderation and answer validation).

## Confirmed feature direction
- Live multiplayer matches against real players.
- Multiple-choice knowledge questions.
- A per-question countdown timer.
- Competitive battle rounds and match progression.
- Gold and in-game currencies/rewards.
- A village/base progression system.
- Friends and clans.
- Leaderboards.

## Core gameplay loop (initial proposal)
1. Player enters matchmaking or invites friends.
2. Players answer timed multiple-choice questions.
3. Correct answers and response speed contribute to round score.
4. Match results award balanced in-game rewards.
5. Players use rewards for cosmetic and progression upgrades.
6. Clans, friends, and ranked ladders provide longer-term goals.

## Design principles
- Fair competition: no purchasable gameplay advantage in ranked matches.
- Clear and readable mobile interface.
- Questions must have verified answers and categorized difficulty.
- Matchmaking should account for skill and connection quality.
- Protect accounts, prevent cheating, and rate-limit answer submissions.
- Rewards and progression should be balanced and transparent.
- Build in small, testable phases; do not launch real-money features before legal and security review.

## Proposed development phases
1. Product specification and game rules.
2. Mobile-friendly playable prototype (question flow, timer, score, results) with bots/local simulation.
3. Account system and backend question bank.
4. Real-time multiplayer and matchmaking.
5. Friends, clans, leaderboard, rewards, and village progression.
6. QA, anti-cheat, accessibility, deployment, and store preparation.

## Open decisions
- Target platform: responsive web prototype first, then Android; confirm whether this is desired.
- Match size and duration.
- Scoring formula and tie-break rules.
- Initial question categories and languages.
- Currency names and reward economy.
- Village upgrades: gameplay utility or cosmetic-only.
- Whether clans have cooperative missions.
- Backend and hosting selection.
