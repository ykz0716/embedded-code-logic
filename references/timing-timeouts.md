# Timing & Timeouts

How to express "wait for this, but not forever" without blocking. Read this when the
question involves delays, timeouts, deadlines, watchdog integration, or "the system
hangs / resets randomly."

## Table of contents
1. The non-blocking delay (poll-with-deadline)
2. Timeouts on every blocking RTOS call
3. Watchdog as backstop, not design tool
4. Deadline-aware scheduling

---

## 1. The non-blocking delay (poll-with-deadline)

The blocking form:
```c
// AVOID in reactive code
vTaskDelay(pdMS_TO_TICKS(200));   // task is deaf to the world for 200 ms
```

The non-blocking form — record when you started waiting, check elapsed time on each
pass:

```c
static uint32_t deadline;
// enter wait:
deadline = xTaskGetTickCount() + pdMS_TO_TICKS(200);
// each pass:
if ((int32_t)(xTaskGetTickCount() - deadline) >= 0) {
    // 200 ms elapsed — time's up, handle it
}
```

Notes:
- **Cast to signed before comparing** (`(int32_t)(now - deadline) >= 0`). Tick
  counters wrap; the subtraction-then-signed-compare handles the wrap correctly
  whereas `now >= deadline` breaks at the 32-bit rollover.
- **`HAL_GetTick()` / `xTaskGetTickCount()` are the usual clocks.** Both wrap at
  ~49 days for a 1 kHz tick; the signed-difference idiom makes that irrelevant.
- This pattern is exactly what the state machine in `state-machines.md` uses for its
  `ST_SETTLING` wait.

---

## 2. Timeouts on every blocking RTOS call

Every `...Take` / `...Receive` / `...Wait` accepts a timeout. Use a finite one and
handle the timeout — never `portMAX_DELAY` in control flow.

```c
// AVOID
xSemaphoreTake(uart_mutex, portMAX_DELAY);   // can hang forever

// PREFER
if (xSemaphoreTake(uart_mutex, pdMS_TO_TICKS(50)) != pdTRUE) {
    return ERR_TIMEOUT;   // caller decides: retry, escalate, fault
}
```

Why this matters even when you "know" it will succeed: hardware fails, cables come
loose, a higher-priority task holds the resource longer than expected. A finite
timeout turns a mysterious field hang into a logged, recoverable event.

**Handle the timeout path.** The worst anti-pattern is `xQueueReceive(q, &x,
pdMS_TO_TICKS(100))` followed by code that uses `x` unconditionally — on timeout the
receive returns `pdFALSE` and `x` is garbage. Always branch on the return value.

When `portMAX_DELAY` is acceptable: a worker task whose *entire purpose* is to block
on its input queue forever (e.g. `uartTask` in the ISR reference). Even then, feed
the watchdog on the timeout branch so a dead producer is detected.

---

## 3. Watchdog as backstop, not design tool

The independent watchdog (IWDG) exists to recover from a hung system, not to be your
primary timing mechanism. Principles:

- **Feed it from a single, low-priority task that itself depends on the others being
  healthy.** If you feed the watchdog from a high-priority task while a low-priority
  task is actually dead-locked, the watchdog never fires — you've defeated it. The
  feed should be *conditional* on the rest of the system making progress.

```c
void watchdogTask(void *arg) {
    for (;;) {
        // only kick the dog if every supervised task has checked in recently
        if (task_h_healthy() && task_l_healthy() && task_m_healthy()) {
            HAL_IWDG_Refresh(&hiwdg);
        }
        // else: let it expire → reset, which is the correct recovery for "stuck"
        vTaskDelay(pdMS_TO_TICKS(WDG_KICK_PERIOD_MS));
    }
}
```

- **Set the timeout comfortably above your worst-case blocked duration.** If your
  longest legitimate blocking wait is 100 ms and the WDT is 50 ms, you'll reset in
  normal operation. Measure first.
- **Fault states must still feed or accept reset.** A fault state that parks forever
  without feeding the WDT will reset the board — sometimes that's desired (fault →
  reboot → clean state), sometimes not. Decide explicitly.
- **Don't kick the dog from inside a stuck loop.** If your main loop is spinning on
  a broken condition and still kicking the WDT, the watchdog can never save you.

---

## 4. Deadline-aware scheduling

When a task has multiple things to service and limited time, compute a deadline and
let the remaining budget drive your blocking calls:

```c
void serviceTask(void *arg) {
    for (;;) {
        uint32_t deadline = xTaskGetTickCount() + pdMS_TO_TICKS(CYCLE_MS);

        // spend remaining budget waiting for the highest-value event
        TickType_t left = deadline - xTaskGetTickCount();
        if ((int32_t)left > 0) {
            EventBits_t bits = xEventGroupWaitBits(
                events, BIT_A | BIT_B, pdTRUE, pdFALSE, left);
            if (bits & BIT_A) handle_a();
            if (bits & BIT_B) handle_b();
        }
        // always run periodic work regardless, bounded by the cycle
        run_periodic();
    }
}
```

This guarantees the periodic work runs at least once per `CYCLE_MS` no matter what
the event stream does, and never blocks longer than the remaining budget. It's the
shape behind any soft-real-time loop: **compute the budget, spend it on the most
important wait, then do the must-run work.**

The recurring theme across this file: every wait is bounded, every timeout has a
handler, and the system can always tell you *why* it gave up rather than hanging
silently.
