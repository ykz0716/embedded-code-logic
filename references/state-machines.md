# State Machines

Patterns for building non-blocking, auditable state machines. Read this when the user
is designing a protocol parser, a driver lifecycle, a UI/flow controller, or any
"sequenced" behavior.

## Table of contents
1. The basic enum + switch (Moore)
2. Transition-table form (when the switch gets big)
3. Hidden state — the rot to watch for
4. A worked example: a sensor driver with settle + retry

---

## 1. The basic enum + switch (Moore)

Moore: actions live *in* states, not on transitions. Easiest to verify because "what
does the system do" depends only on the current state.

```c
typedef enum { ST_IDLE, ST_SETTLING, ST_READING, ST_FAULT } sensor_state_t;

static sensor_state_t state = ST_IDLE;
static uint32_t       entered_at;   // tick when we entered current state

void sensor_fsm(uint32_t now) {
    switch (state) {
    case ST_IDLE:
        // wait for an external request (flag set by another task/queue)
        if (request_pending()) {
            start_settle();
            entered_at = now;
            state = ST_SETTLING;
        }
        break;

    case ST_SETTLING:
        if (now - entered_at >= SETTLE_MS) {     // non-blocking "delay"
            trigger_conversion();
            entered_at = now;
            state = ST_READING;
        }
        break;

    case ST_READING:
        if (conversion_done()) {
            publish_result();
            state = ST_IDLE;
        } else if (now - entered_at >= READ_TIMEOUT_MS) {
            state = ST_FAULT;                     // timeout → fault, not hang
        }
        break;

    case ST_FAULT:
        // stay until explicitly reset; feed watchdog here so fault doesn't trip WDT
        if (reset_requested()) {
            retry_count = 0;
            state = ST_IDLE;
        }
        break;

    default:
        state = ST_IDLE;   // defensive: unknown state → known recovery
        break;
    }
}
```

Properties that make this good:
- **No `HAL_Delay`/`vTaskDelay` in the settle wait** — it's a state that checks
  elapsed time, so the task stays responsive and can service other events.
- **Every wait has a deadline** (`READ_TIMEOUT_MS`) with an explicit transition to a
  fault state. Nothing can hang.
- **`default` case recovers** to a known state. An out-of-range enum (memory
  corruption, uninitialized RAM) can't send it into the weeds forever.

---

## 2. Transition-table form (when the switch gets big)

Past ~5 states × ~5 events, a nested switch becomes hard to audit. A transition
table makes the whole machine visible at a glance:

```c
typedef enum { EV_REQ, EV_DONE, EV_TIMEOUT, EV_RESET } event_t;

static const struct {
    sensor_state_t from;
    event_t        ev;
    sensor_state_t to;
    void (*action)(void);
} table[] = {
    { ST_IDLE,     EV_REQ,     ST_SETTLING, start_settle   },
    { ST_SETTLING, EV_TIMEOUT, ST_READING,  trigger_conv   }, // settle elapsed
    { ST_READING,  EV_DONE,    ST_IDLE,     publish_result },
    { ST_READING,  EV_TIMEOUT, ST_FAULT,    log_fault      },
    { ST_FAULT,    EV_RESET,   ST_IDLE,     reset_counters },
};

void sensor_dispatch(event_t ev) {
    for (size_t i = 0; i < ARRAY_LEN(table); i++) {
        if (table[i].from == state && table[i].ev == ev) {
            table[i].action();
            state = table[i].to;
            return;
        }
    }
    // no matching transition: explicit "ignore" policy (could also log)
}
```

Why this beats the switch: you can read the entire behavior in one table, you can't
forget a state/event pair (the holes are visible), and adding a transition is one
line with no risk of breaking another branch.

Guard conditions: if a transition needs a guard ("only if voltage > threshold"),
either fold it into the action (action checks and returns without changing state) or
extend the table with a `bool (*guard)(void)` column. Keep guards out of the
`if/else` soup.

---

## 3. Hidden state — the rot to watch for

The single most common state-machine smell: a pile of flags that *together* encode a
state nobody named.

```c
// BUGGY: "are we initializing?" is spread across three flags
bool init_started, spi_ready, cal_pending;
// ...meaning is readable only by the person who wrote it, last week
```

If you ever write `if (init_started && !spi_ready && cal_pending)` to decide what to
do, that is a state. Promote it:

```c
typedef enum { ST_INIT_SPI, ST_INIT_CAL, ST_RUNNING } init_state_t;
```

Now the system can only be in one well-defined place, transitions are explicit, and
impossible combinations (init_started && cal_pending && spi_ready) can't occur. This
is the single highest-leverage refactor you can do to legacy embedded code.

---

## 4. Worked example: sensor driver with settle + retry

Putting it together — a driver that settles, reads, retries on failure a bounded
number of times, then faults. Note the retry *budget*: retries are finite, so the
machine cannot loop forever "trying."

```c
typedef enum { S_IDLE, S_SETTLE, S_CONV, S_RETRY_WAIT, S_FAULT } st_t;

#define MAX_RETRIES  3
#define SETTLE_MS    50
#define RETRY_MS     200
#define CONV_TO_MS   10

static st_t    st = S_IDLE;
static uint32_t entered;
static uint8_t  retries;

void sensor_step(uint32_t now) {
    switch (st) {
    case S_IDLE:
        if (request_pending()) { start_settle(); entered = now; st = S_SETTLE; }
        break;
    case S_SETTLE:
        if (now - entered >= SETTLE_MS) { trigger_conv(); entered = now; st = S_CONV; }
        break;
    case S_CONV:
        if (conv_done())            { publish(); retries = 0; st = S_IDLE; }
        else if (now-entered >= CONV_TO_MS) {
            if (++retries <= MAX_RETRIES) { entered = now; st = S_RETRY_WAIT; }
            else                          { st = S_FAULT; }
        }
        break;
    case S_RETRY_WAIT:
        if (now - entered >= RETRY_MS) { start_settle(); entered = now; st = S_SETTLE; }
        break;
    case S_FAULT:
        kick_watchdog();              // don't starve WDT while faulted
        if (reset_requested())        { retries = 0; st = S_IDLE; }
        break;
    default: st = S_IDLE; break;
    }
}
```

Why this is the shape you want:
- **Non-blocking at every step** — no `Delay`, so the task calling `sensor_step` can
  service other work between calls.
- **Bounded retries** — `MAX_RETRIES` guarantees termination; no infinite retry loop.
- **Fault state feeds the watchdog** — a fault is a known, safe parking state, not a
  silent hang that eventually reboots the board.
- **Every transition is testable in isolation** — you can drive `sensor_step` from a
  unit test by faking `now` and the `*_done()` / `request_pending()` predicates.
