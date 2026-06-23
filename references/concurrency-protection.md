# Concurrency Protection

Worked examples for race conditions, deadlock, and priority inversion. Read this when
the question is about protecting shared state, choosing a primitive, or debugging a
hang/starvation.

## Table of contents
1. Race condition — and the three fixes
2. Deadlock — lock ordering with a matrix
3. Priority inversion — worked example and the mutex fix
4. Which primitive when (cheat sheet)

---

## 1. Race condition — and the three fixes

Classic read-modify-write tear:

```c
// BUGGY: shared counter, ISR + task both increment
volatile uint32_t count;
// task:   count++;   // load, add, store — 3 instructions
// isr:    count++;   // can fire between load and store → lost increment
```

`volatile` does not help here — it only prevents *compiler* caching, not *CPU*
tearing. Three correct fixes, pick by context:

**Fix A — critical section (cheap, use for short regions):**
```c
taskENTER_CRITICAL();
count++;            // or any read-modify-write
taskEXIT_CRITICAL();
```
Disables interrupts up to a priority level for the duration. Use when the region is a
few instructions. Bare-metal equivalent: `__disable_irq()` / `__enable_irq()`, or
raise `BASEPRI`.

**Fix B — atomic single-instruction operation (Cortex-M):**
```c
// count++ as an atomic RMW, no critical section needed
__atomic_fetch_add(&count, 1, __ATOMIC_RELAXED);
```
The hardware `LDREX`/`STREX` primitive does it in a loop. Good for counters and
stats where you don't want to mask interrupts.

**Fix C — single owner via queue/serializer.** If a resource is touched from many
tasks, route all access through one owning task via a queue. No shared mutable state
means no race. This is usually the cleanest design for anything non-trivial.

---

## 2. Deadlock — lock ordering with a matrix

Deadlock needs four conditions (hold one, wait for another, no preemption, circular
wait). You break it by destroying the circular-wait condition with a **global lock
order**: every task acquires locks in the same order.

Track the order in a small matrix so it's auditable:

```
            acquire order →
            L_bus  L_flash  L_radio
L_bus        -       <        <
L_flash      >       -        <
L_radio      >       >        -
```

`L_bus < L_flash` means: if you hold L_bus you may acquire L_flash, but never the
reverse. Any code path that needs two locks must acquire them left-to-right. A path
that grabs L_flash then L_bus is a deadlock seed — reject it in review.

Corollary: **never hold a lock across a blocking call** that could re-enter and need
the same lock. `xSemaphoreTake(L, portMAX_DELAY)` while holding L is asking for it;
the `portMAX_DELAY` also violates Principle 3 (always timeout).

```c
// BUGGY
xSemaphoreTake(L_flash, portMAX_DELAY);
xSemaphoreTake(L_bus, portMAX_DELAY);   // wrong order, and blocks while holding L_flash
...
xSemaphoreGive(L_bus);
xSemaphoreGive(L_flash);
```

```c
// CORRECT
if (xSemaphoreTake(L_flash, MS(50)) != pdTRUE) return ERR_TIMEOUT;
if (xSemaphoreTake(L_bus,    MS(50)) != pdTRUE) { xSemaphoreGive(L_flash); return ERR_TIMEOUT; }
...
xSemaphoreGive(L_bus);
xSemaphoreGive(L_flash);
```

---

## 3. Priority inversion — worked example

Setup:
- **Task H** (high prio): needs sensor reading, takes `resource_mutex`.
- **Task L** (low prio): holds `resource_mutex` doing a long computation.
- **Task M** (medium prio): compute-bound, unrelated.

Sequence without inheritance:
1. L runs, takes the mutex, starts its long computation.
2. H becomes ready, preempts L, tries to take the mutex → blocks (L holds it).
3. M becomes ready, preempts L (M > L). Now M runs for a long time.
4. H — the most important task in the system — is stuck waiting for L, which is
   stuck waiting for M. **M, which is less important than H, has effectively
   blocked H.** This is priority inversion. If it lasts longer than the watchdog,
   the board resets and you get a mystery reboot in the field.

The fix: a **mutex with priority inheritance**. When H blocks on a mutex held by L,
the mutex temporarily *raises L's priority to H's*, so M can no longer preempt L. L
runs to completion, releases the mutex (priority drops back), and H proceeds. In
FreeRTOS, `xSemaphoreCreateMutex()` gives you inheritance; `xSemaphoreCreateBinary()`
does **not**.

```c
// Protecting a shared resource that priority inversion could bite:
SemaphoreHandle_t resource_mutex = xSemaphoreCreateMutex();   // inheritance ✓
// NOT: xSemaphoreCreateBinary()  ← no ownership, no inheritance

void taskH(void *a) {
    if (xSemaphoreTake(resource_mutex, MS(100)) == pdTRUE) {
        read_sensor_shared();
        xSemaphoreGive(resource_mutex);
    }
}
```

**When is a binary semaphore fine?** For *signaling* — ISR gives, task takes, no
shared resource being guarded. Inversion can't happen because no task "holds" a
semaphore the way it holds a mutex; it's just a token. The distinction:
semaphore = "hey, something happened"; mutex = "I own this resource, wait your turn."

---

## 4. Which primitive when (cheat sheet)

| Situation | Use | Why |
|---|---|---|
| ISR → task "event happened" | binary semaphore / task notification | signaling, no ownership needed |
| ISR → task data pipe | queue or SPSC ring buffer | copies by value, safe across boundary |
| Protect shared resource between tasks | **mutex** (`CreateMutex`) | ownership + priority inheritance |
| Very short critical region, ISR↔task shared word | `taskENTER_CRITICAL` | cheaper than a mutex, no allocation |
| Counter / stats update | `__atomic_*` (Cortex-M) | no interrupt masking at all |
| Many tasks need one peripheral | single-owner task + request queue | eliminates shared mutable state |

Default reflex: if the question is "protect this shared thing between two tasks,"
the answer is almost always a **mutex with a timeout**, acquired in a consistent
order, never held across another blocking call.
