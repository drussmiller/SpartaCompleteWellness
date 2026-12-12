---
name: Non-destructive re-engagement skips
description: User-confirmed rules for re-engaging after missed program weeks.
---

Re-engagement must preserve the original program start date and all posts, media, points, and history. The selected week is the last active/completed week before the break; every calendar week after it through and including the current partial week becomes an automatic skip.

**Why:** The user wants illness/absence weeks with zero activity excluded from progress and extended at the end of the program without rewriting the schedule or forfeiting work.

**How to apply:** Replace the prior automatic range while leaving manual skips untouched. If the selected target changes, use the new action time as the cutoff for every retained/new automatic week; an identical repeat preserves the old cutoff. Posts before the cutoff are hidden and do not consume limits, while posts after resuming are active. Keep automatic skips separate from the four manual skips. For completed-week averages (`weeklyAvg` and `teamStats`), exclude all completed skipped weeks from both numerator and denominator in lockstep—applying the post-resume `created_at` cutoff only to the numerator while subtracting the week from the denominator can push Weekly Average over 100%.