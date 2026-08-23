---
description: Reviews training history without editing it. Use for progress review, adherence, stalled lifts, volume drift, or next block.
---

Treat `$ARGUMENTS` as the requested date window, goal, and main lifts.

1. Call `list_history` for the recent training window. Call `show_training_stats` for the rendered summary.
2. Resolve the main lifts from the user's programme and call `get_exercise_history` for each. Use only recorded results; distinguish a missing session from a completed session with weaker performance.
3. Report concisely:
   - adherence across the selected window;
   - lifts whose achieved reps or load progressed;
   - lifts that stalled or regressed and for how many comparable exposures;
   - meaningful drift between planned and completed volume.
4. Use `program-design` principles to propose the next block. Express each possible prescription change as a specific `update_exercise_sets` call with the workout ID, real exercise ID, and before/after values in kilograms.
5. Do not apply any write without explicit user confirmation of the enumerated changes. When pain or injury is mentioned, apply the safety stop and keep any proposed change conservative.
6. State plainly that completed workout history is read-only and cannot be edited. After approved writes finish, call `show_workout_overview` once for the updated workout or plan.
