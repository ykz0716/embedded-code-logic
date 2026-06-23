# ISR ↔ Task Cooperation

Concrete patterns for the ISR→task handoff. Read this when the question involves an
interrupt handler, a "from-ISR" API, a ring buffer, or "my ISR / task hangs or loses
data."

## Table of contents
1. The deferred-interrupt pattern (canonical)
2. `xHigherPriorityTaskWoken` — why the yield matters
3. Lock-free SPSC ring buffer (bare-metal friendly)
4. Common pitfalls

---

## 1. The deferred-interrupt pattern

ISR does the minimum: clears the flag, grabs the byte, signals the task. The task
does everything else.

```c
// --- shared ---
static QueueHandle_t uartRxQueue;

// --- ISR ---
void USART1_IRQHandler(void) {
    BaseType_t woken = pdFALSE;

    if (USART1->SR & USART_SR_RXNE) {            // byte received?
        uint8_t b = (uint8_t)USART1->DR;         // read DR clears RXNE
        xQueueSendFromISR(uartRxQueue, &b, &woken); // hand off by value
    }
    // other flags handled here...

    portYIELD_FROM_ISR(woken);                    // see §2
}

// --- task ---
void uartTask(void *arg) {
    uint8_t b;
    for (;;) {
        if (xQueueReceive(uartRxQueue, &b, pdMS_TO_TICKS(100)) == pdTRUE) {
            // parsing, framing, printf — all the expensive stuff — lives here
            protocol_consume(b);
        } else {
            // 100 ms with no byte: idle handling / watchdog kick
            kick_watchdog();
        }
    }
}
```

Why each piece:
- **Read `DR` to clear `RXNE`.** On most STM32 peripherals the flag clears on the
  data-register read. If you clear it some other way you can drop a byte.
- **`xQueueSendFromISR`, not `xQueueSend`.** The non-FromISR version is undefined
  behavior inside an ISR — it can corrupt scheduler state.
- **Hand off by value (the queue copies the `uint8_t`).** No shared pointer, no
  lifetime problem, no lock needed. This is the whole point of using a queue here.

---

## 2. `xHigherPriorityTaskWoken` — why the yield matters

When an ISR unblocks a task that is *higher priority* than the one the CPU was
running, FreeRTOS sets `woken = pdTRUE`. `portYIELD_FROM_ISR(woken)` then forces a
context switch on ISR return so the high-priority task runs immediately instead of
waiting for the next tick.

If you forget the yield, the system still *works* — but the unblocked task is
delayed by up to one tick (often 1 ms), which silently wrecks latency-sensitive
loops. Always pass the woken flag through and yield at the end of the ISR.

Calling `portYIELD_FROM_ISR` unconditionally (without checking `woken`) is also
acceptable and common; the port checks internally. But never skip it entirely.

---

## 3. Lock-free SPSC ring buffer

When a queue is too heavy or you're bare-metal without an RTOS, a single-producer
single-consumer ring buffer is the right pipe. The trick: **only the ISR touches
`head`, only the task touches `tail`, and each is a word-sized atomic.**

```c
#define RB_SIZE 64
static volatile uint8_t  rb_buf[RB_SIZE];
static volatile uint32_t rb_head;   // written ONLY by ISR
static volatile uint32_t rb_tail;   // written ONLY by task

// ISR (producer) — never blocks
void rx_isr(void) {
    uint32_t next = (rb_head + 1u) % RB_SIZE;
    if (next != rb_tail) {           // not full
        rb_buf[rb_head] = read_data_reg();
        rb_head = next;              // atomic store on 32-bit MCU
    } else {
        // full: drop or count overruns; do NOT block
    }
}

// task (consumer) — in main loop or task
bool rb_pop(uint8_t *out) {
    if (rb_head == rb_tail) return false;        // empty
    *out = rb_buf[rb_tail];
    rb_tail = (rb_tail + 1u) % RB_SIZE;
    return true;
}
```

Why it's safe: the producer reads `rb_tail` (stale value is fine — worst case it
thinks the buffer is fuller than it is, which is conservative) and writes only
`rb_head`. The consumer reads `rb_head` and writes only `rb_tail`. Neither writes a
variable the other writes, so there is no torn read-modify-write. The `% RB_SIZE`
and the `next != rb_tail` fullness check are the invariants that make it correct.

This only holds for **single** producer and **single** consumer. Two producers?
That's a race — go back to a critical section or a queue.

---

## 4. Common pitfalls

- **Calling a non-`FromISR` API from an ISR.** Crashes or corrupts scheduler state.
  The compiler won't catch it.
- **`printf` / `malloc` / any blocking call in the ISR.** `printf` can take
  milliseconds and may block on the UART. Log from the task.
- **Doing the state transition in the ISR.** Move it to the task; the ISR should
  only capture and signal.
- **Forgetting `volatile` on `rb_head`/`rb_tail`.** The task loop may cache
  `rb_head` in a register and never see the ISR's update → the consumer thinks the
  buffer is empty forever.
- **Shared 32-bit counter on an 8/16-bit MCU.** A 32-bit read is two instructions
  there and can tear mid-update. Use a critical section around multi-word reads on
  such cores; on Cortex-M a 32-bit aligned access is atomic, so `volatile` suffices.
- **Re-enabling interrupts inside an ISR.** Don't — the CPU already returns with
  interrupts enabled. Nested interrupts are a separate, deliberate configuration.
