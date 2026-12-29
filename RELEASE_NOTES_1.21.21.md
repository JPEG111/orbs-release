# Orbs 1.21.21

This update improves Discord quest scanning and interrupted queue recovery.

- Recovers from temporary accessibility read failures and changing quest lists.
- Shows quests found during an incomplete scan for review without adding them to the queue.
- Keeps a paused queue intact during a review scan. Review mode does not accept quests or open eligible game menus.
- Saves queues and session progress atomically so a failed write preserves the previous file.
- Validates saved checkpoints before restoring a queue and shows the reason when an audit stops a session.
- Adds clearer English and Arabic messages for scanner, storage, and recovery failures.

The source suite passed 755 tests with one skipped. Two simulated Arabic interface checks passed. This installer has not been validated against a live Discord session. Check quest state and credit directly in Discord.
