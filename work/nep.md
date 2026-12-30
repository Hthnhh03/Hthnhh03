[← Back to Hà’s profile](https://github.com/Hthnhh03)

# Nếp

**Product design** · Personal project

I wanted a planner that could show me one small thing to do today without losing sight of a goal several months away. That became **Nếp**, an offline app that links daily tasks to longer plans.

## Recovering a task without losing newer work

If I delete one task by mistake, restoring yesterday’s backup could undo everything I’ve done since. I designed two recovery options for different situations.

| Situation | Recovery option |
| --- | --- |
| I accidentally deleted a task. | Restore that single task from Trash within 30 days. |
| I need my plan on another device. | Export a backup file and import it on the other device. |

![Concept mockup. Review test cases is restored from Trash to Today with its original goal, alongside the existing completed task.](../assets/restore.svg)

## A recovery test

1. Link **Review test cases** to the goal **Launch a prototype**.
2. Delete the task, then add and complete **Map user flow**.
3. Restore **Review test cases** from Trash.

| Check | Expected result |
| --- | --- |
| Restored task | Appears once in Today and disappears from Trash. |
| Goal link | Still points to Launch a prototype. |
| Newer work | Map user flow remains complete. |
| Progress | Today shows one of two tasks complete. |

A test that only looks for the restored task’s title would miss a broken goal link or a change to the newer task.
