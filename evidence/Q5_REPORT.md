# Question 5 Report: Inter-Task Communication via FreeRTOS Binary Semaphore

**Platform:** Arduino MKR Zero (`ATSAMD21G18A` — ARM Cortex-M0+ @ 48 MHz)  
**Toolchain:** GCC (`arm-none-eabi-gcc`) with pure CMSIS (`sam.h`) register-level GPIO & SERCOM5 UART (`115200` baud + USB CDC mirror)  
**IPC Mechanism Used:** FreeRTOS **Binary Semaphore** (`xSemaphoreCreateBinary()`, `xSemaphoreTake()`, `xSemaphoreGive()`)  
**Source Code:** [`src/app/q5_main.c`](../src/app/q5_main.c) / [`questions/q5_main.c`](../questions/q5_main.c) | [`src/app/FreeRTOSConfig.h`](../src/app/FreeRTOSConfig.h)  
**Compiled Binary:** [`binaries/q5_binary_semaphore.bin`](../binaries/q5_binary_semaphore.bin) ([`.elf`](../binaries/q5_binary_semaphore.elf))  
**Hardware Demonstration Video (<5 MB):** [`evidence/demo_video.mp4`](./demo_video.mp4) (`3.89 MB`)

---

## 1. Implementation Overview

The FreeRTOS Mutex (`xSemaphoreCreateMutex()`) was replaced with a **FreeRTOS Binary Semaphore** (`xSemaphoreCreateBinary()`) to synchronize access to shared Header Pin 1 (`PORT_PA23`) and Onboard LED (`PB08`) between `Task1_LedOn` (`const int PRIORITY_TASK_LED_ON = 1`) and `Task2_LedOff` (`const int PRIORITY_TASK_LED_OFF = 3`), while `Task3_Serial` (`const int PRIORITY_TASK_SERIAL = 2`) prints UART status heartbeats every `1000 ms`:
- In `app_init()`, `xLedSemaphore` is created via `xSemaphoreCreateBinary()` and immediately given once (`xSemaphoreGive(xLedSemaphore)`) so the initial synchronization token is available.
- `vTaskLedOn` acquires the semaphore via `xSemaphoreTake(xLedSemaphore, portMAX_DELAY)`, drives Pin 1 ON, actively waits `500 ms`, releases the semaphore via `xSemaphoreGive(xLedSemaphore)`, and calls `taskYIELD()`.
- `vTaskLedOff` acquires the semaphore via `xSemaphoreTake(xLedSemaphore, portMAX_DELAY)`, drives Pin 1 OFF, delays `1000 ms` via `vTaskDelay()`, releases the semaphore via `xSemaphoreGive(xLedSemaphore)`, and yields for `100 ms`.

---

## 2. Hardware UART Evidence: Binary Semaphore vs. Mutex

### 2.1 Binary Semaphore (`xSemaphoreCreateBinary()`, No Priority Inheritance)
- **Capture File:** [`caseB_no_priority_inheritance_uart.txt`](./caseB_no_priority_inheritance_uart.txt)

```text
[t=100535 ms] Task1_LedOn  (EffPrio=1): GPIO Pin 1 -> ON  (active wait 500ms) | Counts(T1=66, T2=66, T3=100) | Pin1=ON
[t=101009 ms] Task3_Serial (EffPrio=2): UART Status Heartbeat (task-delay 1000ms) | Counts(T1=66, T2=66, T3=101) | Pin1=ON
[t=101045 ms] Task1_LedOn  (EffPrio=1): 500ms active wait done -> Give mutex & taskYIELD() | Counts(T1=66, T2=66, T3=101) | Pin1=ON
[t=101056 ms] Task2_LedOff (EffPrio=3): GPIO Pin 1 -> OFF (task-delay 1000ms) | Counts(T1=66, T2=67, T3=101) | Pin1=OFF
...
[t=103597 ms] Task1_LedOn  (EffPrio=1): GPIO Pin 1 -> ON  (active wait 500ms) | Counts(T1=68, T2=68, T3=103) | Pin1=ON
[t=104039 ms] Task3_Serial (EffPrio=2): UART Status Heartbeat (task-delay 1000ms) | Counts(T1=68, T2=68, T3=104) | Pin1=ON
[t=104107 ms] Task1_LedOn  (EffPrio=1): 500ms active wait done -> Give mutex & taskYIELD() | Counts(T1=68, T2=68, T3=104) | Pin1=ON
[t=104118 ms] Task2_LedOff (EffPrio=3): GPIO Pin 1 -> OFF (task-delay 1000ms) | Counts(T1=68, T2=69, T3=104) | Pin1=OFF
```

### 2.2 Mutex (`xSemaphoreCreateMutex()`, Priority Inheritance Enabled)
- **Capture File:** [`caseC_priority_inheritance_uart.txt`](./caseC_priority_inheritance_uart.txt)

```text
[t=36207 ms] Task1_LedOn  (EffPrio=1): GPIO Pin 1 -> ON  (active wait 500ms) | Counts(T1=24, T2=24, T3=36) | Pin1=ON
[t=36717 ms] Task1_LedOn  (EffPrio=3): 500ms active wait done -> Give mutex & taskYIELD() | Counts(T1=24, T2=24, T3=36) | Pin1=ON
[t=36728 ms] Task2_LedOff (EffPrio=3): GPIO Pin 1 -> OFF (task-delay 1000ms) | Counts(T1=24, T2=25, T3=36) | Pin1=OFF
[t=36738 ms] Task3_Serial (EffPrio=2): UART Status Heartbeat (task-delay 1000ms) | Counts(T1=24, T2=25, T3=37) | Pin1=OFF
```

---

## 3. Performance & Determinism Evaluation

### Did the Binary Semaphore work "better" than the Mutex in terms of performance? Why?
**No.** Although a Binary Semaphore avoids the small kernel overhead of priority-inheritance tracking on `Take`/`Give`, it delivered **worse real-time task performance and responsiveness** than the Mutex:
- Because a FreeRTOS Binary Semaphore has **no task ownership and no Priority Inheritance**, `Task1_LedOn` stays at **`EffPrio=1`** while holding the semaphore during its `500 ms` active wait, even after high-priority `Task2_LedOff` (`EffPrio=3`) wakes up and blocks waiting for the pin.
- As seen in the hardware capture at **`t = 101009 ms`** and **`t = 104039 ms`**, medium-priority `Task3_Serial` (`EffPrio=2`) preempts `Task1_LedOn` (`EffPrio=1`) mid-critical-section, stretching `Task1_LedOn`'s critical section and delaying high-priority `Task2_LedOff` (`EffPrio=3`) (**Priority Inversion**).
- With the **Mutex**, FreeRTOS automatically elevates `Task1_LedOn` from `EffPrio=1` to `EffPrio=3` (`t = 36717 ms`), preventing `Task3_Serial` from preempting the critical section and ensuring `Task2_LedOff` runs immediately upon release (`t = 36728 ms`).

### Which mechanism is preferable for deterministic operation?
**The FreeRTOS Mutex (`xSemaphoreCreateMutex()`) is preferable for deterministic operation** whenever tasks of different priorities share a mutually exclusive hardware resource (such as GPIO Pin 1 / LED):
- **Priority Inheritance** bounds priority inversion so high-priority tasks cannot be indefinitely delayed by unrelated medium-priority tasks.
- **Strict task ownership** (only the task that took the mutex can give it back) prevents accidental token corruption from another task or ISR, unlike a binary semaphore which is designed for signaling/synchronization rather than exclusive resource protection.

---

## 4. Reflection: One Challenge & Future Prevention

- **Challenge Encountered:** Unlike `xSemaphoreCreateMutex()`, which initializes in the available (`1`) state, `xSemaphoreCreateBinary()` initializes in the **empty (`0`) state**. Omitting the initial `xSemaphoreGive(xLedSemaphore)` call during initialization causes both `Task1_LedOn` and `Task2_LedOff` to block indefinitely on `xSemaphoreTake(..., portMAX_DELAY)` (immediate deadlock, Pin 1 never toggles).
- **How to Avoid It in Future:** Always verify the initial state of FreeRTOS synchronization primitives in the API specification and wrap semaphore creation, initial `xSemaphoreGive()`, and `NULL`/return-value checks in a single initialization block before starting the scheduler.

---

## 5. Suggested Submission Summary (for Moodle Textbox)

> **GitHub Repository:** `<YOUR_GITHUB_REPO_URL>`  
> **Mechanism Used:** Replaced the mutex with a **FreeRTOS Binary Semaphore** (`xSemaphoreCreateBinary()`, `xSemaphoreTake()`, `xSemaphoreGive()`) in `src/app/q5_main.c` (`questions/q5_main.c`), compiled to `binaries/q5_binary_semaphore.bin`.  
> **Performance & Determinism:** The Binary Semaphore did **not** perform better than the Mutex. Because a binary semaphore lacks task ownership and Priority Inheritance, `Task1_LedOn` remains at `EffPrio=1` while holding the resource, allowing medium-priority `Task3_Serial` (`EffPrio=2`) to preempt it (`t=101009 ms`, `t=104039 ms`) and delay high-priority `Task2_LedOff` (`EffPrio=3`) (**Priority Inversion**). The **Mutex (`xSemaphoreCreateMutex()`)** is preferable for deterministic real-time operation because Priority Inheritance boosts the holder (`EffPrio: 1 -> 3`) and bounds worst-case blocking time.  
> **Challenge & Future Fix:** `xSemaphoreCreateBinary()` creates the semaphore empty (`0`), unlike a mutex (`1`), which causes an immediate deadlock if `xSemaphoreGive()` is omitted at startup. In future, pair `xSemaphoreCreateBinary()` with an immediate, checked `xSemaphoreGive()` before calling `vTaskStartScheduler()`.
