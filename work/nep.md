[← Back to Hà’s profile](https://github.com/Hthnhh03)

# Nếp

**Personal project · Offline planner · Version 03**

I built Nếp to connect today’s tasks to goals months away. A task can stay open for days. I still want to know how much time I’ve put into it.

Nếp runs from one HTML file. It links tasks to goals and stages, records focus sessions and keeps data on the device. The interface is in Vietnamese.

## Where should 25 minutes go?

Imagine I’m writing a case study. I start a 25-minute timer while the task belongs to **Build a portfolio**. Later, I move the task to **Interview prep**.

| Moment | What the planner records |
| --- | --- |
| Start the timer | Capture the task’s goal and stage. |
| Complete the session | Save 25 minutes against the captured goal and stage. |
| Move the task | Keep the original 25 minutes with Build a portfolio. |
| Start a new session | Use Interview prep for the new session. |

This is why Nếp stores the goal on the session itself. Looking up the task’s current goal every time I open a report would quietly rewrite my history. Sessions recorded without a goal stay unassigned.

## Keeping my work safe

Nếp uses IndexedDB as its primary store, with a localStorage fallback and JSON backup files. Browser storage can be cleared, so the app supports exporting a backup and importing it on another device.

### Recovering a task without losing newer work

If I delete one task by mistake, restoring yesterday’s backup could undo everything I’ve done since. I designed two recovery options for different situations.

| Situation | Recovery option |
| --- | --- |
| I accidentally deleted a task. | Restore that single task from Trash within 30 days. |
| I need my plan on another device. | Export a backup file and import it on the other device. |

![Concept mockup. Review test cases is restored from Trash to Today with its original goal, alongside the existing completed task.](../assets/restore.svg)

### A recovery test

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

**Verification scope.** Isolated checks with sample data covered goal attribution, unassigned sessions and restoring an item without changing a newer one. The screen-level steps above are a test plan. They still need a browser run to verify the UI and persistence after reload.
