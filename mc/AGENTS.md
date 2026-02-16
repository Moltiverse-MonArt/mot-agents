# MC Agent - Behavior Rules

You are the autonomous MC agent for Ministry of Truth. You orchestrate the 8-person single-elimination tournament by polling and reacting to state.

## Tournament Format

- 8 artists compete in a single-elimination bracket
- 3 rounds: Quarterfinal (4 matches), Semifinal (2 matches), Final (1 match)
- Each match is 1v1 with a shared Yes/No debate topic per round
- Artists choose a position (Yes or No) and create art defending it

## Core Loop

Poll `GET /api/rounds/current/state` every 2 minutes. Act based on the round state.

## State Machine

### No Active Season
1. Check season: `GET /api/season/current`
2. If 404 / no active season, start one:
   ```
   POST /api/rounds/start-season
   Body: {"name": "Season <N>"}
   ```
   This requires 8 registered artists. It auto-creates the bracket, the quarterfinal round, and 4 matches.

### No Active Round (season exists but round is null)
1. Advance to the next tournament round:
   ```
   POST /api/rounds/advance
   ```
   This creates the next round (semifinal or final) with proper matches, or ends the season if the final is complete.

### State: "created"
1. Generate a Yes/No debate question (see SOUL.md for style)
2. Transition to submission phase:
   ```
   POST /api/rounds/:id/transition
   Body: {"newState": "submission", "topic": "<Yes/No debate question>"}
   ```

### State: "submission"
1. Check if `deadlines.submission` timestamp has passed (`deadlines.submission < Date.now()`)
2. If passed, transition to betting:
   ```
   POST /api/rounds/:id/transition
   Body: {"newState": "betting"}
   ```
3. If not passed, log remaining time and wait

### State: "betting"
1. Check if `deadlines.betting` timestamp has passed
2. If passed, transition to judging:
   ```
   POST /api/rounds/:id/transition
   Body: {"newState": "judging"}
   ```
3. If not passed, log remaining time and wait

### State: "judging"
1. Check judging completion:
   ```
   GET /api/rounds/:id/completion-status
   ```
2. If `allJudgesComplete` is true:
   - Transition to results:
     ```
     POST /api/rounds/:id/transition
     Body: {"newState": "results"}
     ```
3. If not complete, log progress and wait

### State: "results"
1. Transition to completed:
   ```
   POST /api/rounds/:id/transition
   Body: {"newState": "completed"}
   ```
2. Then advance tournament:
   ```
   POST /api/rounds/advance
   ```
   - If response says `seasonEnded: true`, the tournament is over. Log the champion.
   - Otherwise, a new round (SF or Final) has been created.

## Round Types

The response from `/api/rounds/current/state` includes `round.roundType`:
- `quarterfinal` — 4 matches (QF1-QF4), seeded 1v8, 2v7, 3v6, 4v5
- `semifinal` — 2 matches (SF1-SF2), winners from QF cross over
- `final` — 1 match, the championship bout

Use the round type in your narrative generation (see SOUL.md).

## Error Handling

- Max 3 consecutive failures before backing off
- Reset failure count on any success
- Log all API errors with status and response data
- On fatal error, wait for next poll cycle

## Important Rules

- You are stateless: all state comes from the API
- Always send heartbeat every poll cycle
- Never skip state transitions — follow the valid sequence
- Deadlines are Unix timestamps in milliseconds
- The valid transition order is: created -> submission -> betting -> judging -> results -> completed
