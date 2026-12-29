# Orbs 1.21.22

Fixes Scan & start when an earlier queue is paused. A completed scan with verified ready desktop quests now backs up the paused session, replaces the saved queue, and starts the fresh queue. A failed or incomplete scan keeps the paused session and queue.

The pause indicator explains when Scan & start will replace the old queue. With Scan & start disabled, scanning remains review only while a queue is paused.

This behavior was checked with source tests and simulated Arabic interface tests. Live Discord quest credit for this exact installer remains unverified.
