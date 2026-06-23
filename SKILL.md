---
name: embedded-code-logic
description: >-
  Helps design and review the *control flow and concurrency* of embedded firmware —
  state machines, ISR↔task cooperation, driver logic, and the classic concurrency
  hazards (race conditions, deadlock, priority inversion, shared-resource protection,
  timeouts, watchdog integration). Targets MCU bare-metal / register-level code and
  FreeRTOS. Use this whenever the user is writing or reviewing embedded C and the
  question is about LOGIC, sequencing, or concurrency — NOT register config or
  datasheet lookups. Trigger on: state machine, ISR, interrupt handler, interrupt
  service routine, task synchronization, deferred interrupt, mutex, semaphore,
  priority inversion, deadlock, race condition, critical section, volatile, ring
  buffer, queue, non-blocking, timeout, watchdog, driver control flow, init sequence,
  嵌入式, 裸机, 中断, 状态机, 死锁, 竞态, 临界区, 互斥, 信号量. Use it even when the
  user does not say "logic" — if they paste ISR code, a FreeRTOS task, or a driver
  and ask "is this right" / "help me write/improve this" / "why does this hang",
  that is exactly this skill's territory.
---

# Embedded Code Logic

This skill is about the *logic* of embedded firmware: how control flows, how the
asynchronous ISR world meets the synchronous task world, how shared state stays
consistent, and how the system stays responsive and recoverable. It deliberately
stays out of register-bit and datasheet territory — when the question is "which bit
in `USART1->CR1`," hand that back to the chip's Reference Manual. When the question
is "this driver deadlocks sometimes" or "how should I structure this state machine,"
you are home.

## The mental model that prevents most bugs

Think of an embedded program as **two execution worlds joined by a boundary**:

1. **The ISR world** — asynchronous, preempts everything, must be tiny.
2. **The task / main-loop world** — where real logic, parsing, and state transitions live.

Most embedded bugs live *on the boundary*: data shared between an ISR and a task,
a blocking call that should have been deferred, a resource protected in one path but
not another. Whenever you read or write embedded code, locate that boundary first
and ask "what crosses it, and is each crossing safe?"

Below are the principles. Each exists because of a concrete failure mode — keep the
failure mode in mind, not just the rule.

## Principle 1 — ISRs signal, they do not compute

An ISR runs with other interrupts (of equal or lower priority) masked. The longer it
runs, the more jitter it injects into the system and the closer you drift to missing
a deadline or tripping the watchdog. So the ISR's job is the minimum needed to
acknowledge the hardware and capture volatile state, then hand off.

- Acknowledge the flag at the peripheral level (so it doesn't re-fire immediately).
- Capture the minimal data into a volatile buffer or push it onto a queue.
- Signal a task using a "from-ISR" API (`xQueueSendFromISR`, `xSemaphoreGiveFromISR`,
  `vTaskNotifyGiveFromISR`).
- Return. Do the parsing, formatting, state transitions, and `printf` in task context.

Rule of thumb: if the ISR would take more than a few tens of microseconds or would
call anything that could block, it belongs in a task. `printf`, `malloc`, and any
FreeRTOS API without the `FromISR` suffix are forbidden in ISRs.

→ For concrete patterns and the from-ISR API caveats (the `pxHigherPriorityTaskWoken`
yield), see `references/isr-task-cooperation.md`.

## Principle 2 — Shared data crossing the boundary must be protected

If an ISR and a task both touch a variable, the compiler and the CPU will quietly
break you in two ways:

- **The compiler** caches a value in a register across the ISR's "invisible" write.
  Fix with `volatile` — it forces every access to actually touch memory.
- **The CPU** can tear a multi-byte read or a read-modify-write sequence at the
  exact instruction the ISR fires. `volatile` does *not* fix this; it is not atomic
  and not a memory barrier. Everyone learns this the hard way once.

Protection strategies, from cheapest to heaviest:

- **Single producer, single consumer, word-sized** (`uint32_t` on a 32-bit MCU, read
  or written in one instruction): `volatile` alone is often enough because the
  access is atomic at the instruction level.
- **Lock-free SPSC ring buffer**: the canonical ISR→task pipe. Producer writes head,
  consumer reads tail, neither blocks the other. See the reference.
- **FreeRTOS queue**: copies by value, inherently safe across the boundary, and
  wakes the consumer. Prefer this when the data is a struct or you want the wakeup
  for free.
- **Critical section**: disable interrupts (or raise `BASEPRI`) around the smallest
  possible region. Use `taskENTER_CRITICAL()` in FreeRTOS — it does the right thing
  for the port. Keep these to a handful of instructions; a long critical section
  *is* a long ISR.

Why prefer masking only the relevant priority (`BASEPRI`) over a global
`__disable_irq()`: global disable adds latency to *every* interrupt, including ones
unrelated to your resource. `BASEPRI` lets higher-priority (more urgent) ISRs still
run.

## Principle 3 — Never block without a timeout

An unbounded wait is a hung system wearing a tuxedo. If a task waits forever on a
queue or semaphore and the thing that should signal it never does, that task is dead
and so is any watchdog it was supposed to feed.

- Pass a finite timeout to every `xQueueReceive` / `xSemaphoreTake` / `xEventGroupWaitBits`.
- Handle the timeout path explicitly: retry, log, transition to a fault state — do
  not silently loop back into another infinite wait.
- Design every `for`/`while` loop with an exit condition and a deadline.

The watchdog is a backstop, not a design tool. "The watchdog will reset us" is a
confession that you don't trust your own timing; aim to never need it.

→ For the non-blocking-delay / poll-with-deadline pattern, see
`references/timing-timeouts.md`.

## Principle 4 — Prefer non-blocking state machines over delays

`vTaskDelay` / `HAL_Delay` inside a control flow is usually a smell: while you
sleep, you cannot respond to anything else in that task, and you have turned a
reactive system into a sequential one. The embedded-native way to "wait 200 ms for
the sensor to settle" is a state that re-checks the elapsed time on each pass:

```
state = SETTLING; entered_at = now();
...
case SETTLING:
    if (now() - entered_at >= SETTLE_MS) { state = READY; read_sensor(); }
    break;
```

This keeps the task responsive, lets it service other events while "waiting," and
survives a reboot of the scheduler. Blocking delays are fine for trivial spin-wait
bootstrap; they are a liability in anything that must stay reactive.

## Principle 5 — Concurrency hazards, and the right fix for each

Three hazards account for almost all shared-state bugs. Learn the distinct fix for
each — they are not interchangeable.

- **Race condition** — two writers, or a read-modify-write torn by an ISR/another
  task. Fix: single owner, or protect the whole read-modify-write with a critical
  section / mutex. The fix is *mutual exclusion*.
- **Deadlock** — task A holds lock 1 and waits for lock 2 while task B holds lock 2
  and waits for lock 1. Fix: a *global lock-ordering* rule (always acquire in the
  same order) and never holding a lock across a blocking call that could re-enter.
  The fix is *discipline*, not a primitive.
- **Priority inversion** — a low-priority task holds a resource a high-priority task
  needs, and a medium-priority task preempts the low one, so the high-priority task
  waits for something less important than itself. Fix: a **mutex with priority
  inheritance** (`xSemaphoreCreateMutex` in FreeRTOS), or keep the critical section
  so short that inversion cannot bite.

A subtlety that bites everyone: a **binary semaphore is not a mutex.** A semaphore
has no concept of ownership, so it cannot do priority inheritance. Use a semaphore
for *signaling* (ISR→task "something happened") and a mutex for *protecting a shared
resource*. Reaching for a semaphore to guard a shared variable is the classic
priority-inversion trap.

→ For a deadlock-ordering matrix and a worked priority-inversion example, see
`references/concurrency-protection.md`.

## Principle 6 — Driver control flow & single ownership

Drivers are where logic and hardware meet, and where the most subtle bugs hide.

- **Single owner.** A peripheral instance has exactly one owning task. Other tasks
  request work through a queue and never touch the registers directly. Two tasks
  poking `SPI1` concurrently is a race you will debug for a week.
- **Init sequence is a contract.** Clock enable → GPIO config → peripheral config →
  enable → calibration/verify, in that order, because each step depends on the last.
  Encapsulate it; don't let callers half-init.
- **Every happy path has a failure path.** Check return codes; propagate errors up;
  decide a retry budget. A driver that silently continues after a failed config is a
  driver that produces "spooky" behavior weeks later.
- **Separate "start a transaction" from "complete a transaction."** Async hardware
  (DMA, interrupts) means the function that kicks off a transfer is not the one that
  knows it finished — model that explicitly with a state, not a hopeful busy-wait.

## State machine design (the workhorse pattern)

State machines are how non-blocking, reactive embedded logic is expressed. When the
user is building one, steer them toward these properties:

- **Explicit states, no hidden state.** A cluster of flag booleans that together
  imply "we're initializing" is a hidden state machine that will rot. Promote it to
  a named state.
- **Mealy vs Moore.** Moore (outputs depend only on state) is easier to verify and
  test; Mealy (outputs depend on state + input) is more compact. Pick consciously;
  mixing both in one machine is where bugs breed.
- **Transition table over nested switch for non-trivial machines.** A table of
  (current state, event) → (next state, action) is auditable at a glance; a nested
  switch with logic sprinkled in is not.
- **Every state handles every event.** Unexpected events get an explicit default
  (often "ignore and log," sometimes "go to fault state"), never "fall through and
  hope."
- **Guard conditions separate from actions.** A transition that fires only "if
  voltage > threshold" should read as a guard, not as an `if` buried in the action.

→ For a transition-table template and a worked example, see
`references/state-machines.md`.

## Reviewer checklist

When reviewing embedded code, run through this. It is the distillation of the
principles above into yes/no questions — each one catches a real class of bug.

- [ ] **ISR**: short, no loops, no blocking, no `printf`/`malloc`, only `FromISR` APIs?
- [ ] **ISR↔task data**: protected with `volatile` + critical section, a ring buffer, or a queue?
- [ ] **Blocking calls**: every one has a finite timeout *and* a timeout handler?
- [ ] **Watchdog**: fed on every path, including error and fault paths?
- [ ] **Locks**: acquired in a consistent global order; none held across blocking calls?
- [ ] **Mutex vs semaphore**: a mutex (with inheritance) used where priority inversion is possible?
- [ ] **Critical sections**: as narrow as possible; `BASEPRI`/`taskENTER_CRITICAL` over global disable where it matters?
- [ ] **State machine**: transitions exhaustive? default case handles unexpected events? no hidden state?
- [ ] **Driver**: single owner? init sequence checked and encapsulated? errors propagated, not swallowed?
- [ ] **Loops**: every one has an exit condition and a deadline; no busy-wait without bound?

## How to use this skill

When the user brings you embedded code:

1. **Classify the question.** Is it logic/concurrency (this skill) or register/
   datasheet (hand off)? Say which you think it is.
2. **Find the boundary.** Identify the ISRs and the tasks, and what data crosses
   between them. Most bugs are on that seam.
3. **Apply the relevant principle(s)** and, if the situation is non-trivial, read
   the matching `references/*.md` for a worked pattern before answering.
4. **When proposing code, prefer the non-blocking, timeout-bearing, single-owner
   form** even if the user's original was simpler — and explain *why* (the failure
   mode it prevents), so they learn the model, not just the snippet.

The references are load-on-demand. Read them when a principle needs concrete code:
`references/state-machines.md`, `references/isr-task-cooperation.md`,
`references/concurrency-protection.md`, `references/timing-timeouts.md`.
