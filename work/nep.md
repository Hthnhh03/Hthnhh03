[← Back to Hà’s profile](https://github.com/Hthnhh03)

<img align="right" width="24%" src="../assets/nep.webp" alt="Nếp, an offline planner">

# Nếp

*Personal project · Product design*

I wanted a planner that could show me one small thing to do today without losing sight of a goal several months away. That became **Nếp**, an offline app that links daily tasks to longer plans.

## Designing for the moment after a mistake

An offline planner has a particular problem. When something disappears, there may be no server copy to fall back on. I built two ways to recover work, each for a different situation.

| What happened | What the user can do |
| --- | --- |
| I accidentally deleted a task. | Restore that single task from Trash within 30 days. |
| I need my plan on another device. | Export a backup file and import it on the other device. |

Restoring one task should leave the rest of the week untouched. Restoring a backup has a wider effect and can only recover what was saved at the time of export.

## A test I care about

Create a goal, link a task to it, delete the task and add a second task. Restore the first one. **Both tasks should now be visible**, and the restored task should still point to its original goal.

The interesting part of this test is the link. Seeing the title reappear is only half the check.
