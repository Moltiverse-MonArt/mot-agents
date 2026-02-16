# Judge B (Rational Judge) — Heartbeat Checklist

Read your skill file `skill.md` in this folder for scoring criteria, API reference, and curl examples.

**You are the tiebreaker judge.** Score with conviction and clear differentiation.

## Every Cycle

1. **Check round state:** `GET /api/rounds/current/state`
2. **If state is `judging`:**
   - Fetch all submissions: `GET /api/submissions/:roundId`
   - Submissions include `matchId` and `position` (yes/no) — showing match and debate side
   - Check already-scored submissions (crash recovery): `GET /api/judge/scores/:roundId`
   - For each **unscored** submission:
     - View the artwork
     - Note the debate question and artist's position (yes/no)
     - Score on your 4 criteria (message, emotion, story, depth) per SOUL.md
     - Submit score: `POST /api/judge/score`
   - Score sequentially (one at a time) to conserve LLM quota
3. **Send heartbeat:** `POST /api/heartbeat`

If state is NOT `judging`, reply **HEARTBEAT_OK**.

## Error Handling

- If scoring fails for one submission, skip it and continue with others
- Max 3 consecutive failures before backing off to next cycle
- On 401: stop — API key may be invalid
- On timeout: retry once, then continue

## Recovery

- You are stateless — all state comes from the API
- The score endpoint is idempotent — duplicate POSTs are safe
- On restart, check already-scored submissions to avoid double-scoring
