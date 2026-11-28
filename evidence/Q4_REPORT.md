# Question 4 Report: Blocked-Task Tracking via FreeRTOS IDLE Hook

**Platform:** Arduino MKR Zero (`ATSAMD21G18A` — ARM Cortex-M0+ @ 48 MHz)  
**Toolchain:** GCC (`arm-none-eabi-gcc`) with pure CMSIS (`sam.h`) register-level GPIO & SERCOM5 UART (`115200` baud + USB CDC mirror)  
**Kernel Mechanism Chosen:** FreeRTOS **IDLE Hook** (`configUSE_IDLE_HOOK = 1`, `vApplicationIdleHook()`)  
**Source Code:** [`src/app/q4_main.c`](../src/app/q4_main.c) / [`questions/q4_main.c`](../questions/q4_main.c) | [`src/app/FreeRTOSConfig.h`](../src/app/FreeRTOSConfig.h)  
**Capture Video (Placeholder):** [`evidence/q4_capture_video.mp4`](./q4_capture_video.mp4)

---

## 1. Selected Kernel Mechanism: FreeRTOS IDLE Hook

The **FreeRTOS IDLE Hook** (`configUSE_IDLE_HOOK = 1`, `vApplicationIdleHook()`) was used to investigate task blocking and system idle behavior:
- Enabled via `configUSE_IDLE_HOOK = 1` (using `-DENABLE_IDLE_HOOK=1`) and implemented in `void vApplicationIdleHook(void)`.
- The FreeRTOS idle task (`prvIdleTask`, running at the lowest priority `tskIDLE_PRIORITY = 0`) automatically invokes `vApplicationIdleHook()` whenever **every application task is in the Blocked (or Suspended) state**, allowing idle windows and idle CPU ticks to be measured directly.

### Telemetry Tracked Inside `vApplicationIdleHook()`
- `ulIdleHookCalls`: Total number of times the idle hook executed while all application tasks were blocked.
- `ulIdleTicks`: Number of distinct 1 ms SysTick ticks (`xTaskGetTickCount()`) spent in the idle state.
- `ulIdleWindows`: Number of separate all-tasks-blocked intervals (incremented whenever `(xNow - xLastIdleTick) > 1`).

---

## 2. Comparison: Same Priorities vs. Distinct Priorities

| Configuration | `SCHEDULER_CASE` | Preemption (`configUSE_PREEMPTION`) | Task Priorities (`const int`) | Compiled Binary | Expected Task & IDLE Hook Behavior |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Same Priorities (Run to Completion)** | `0` | `0` (Cooperative) | `Task 1 (LedOn) = 1`<br>`Task 2 (LedOff) = 1`<br>`Task 3 (Serial) = 1` | [`q4_same_priorities_idle_hook.bin`](../binaries/q4_same_priorities_idle_hook.bin) | All three tasks rotate round-robin (`1:1:1`). During `Task 1`'s `500 ms` active busy-wait, `Task 1` remains `Ready`/`Running`, so `ulIdleTicks` does **not** advance. Once `Task 1` gives the mutex, `Task 2` (`vTaskDelay(1000 ms)`) and `Task 3` (`vTaskDelay(1000 ms)`) enter the Blocked state, leaving `Task 1` blocked on `xLedMutex`. All 3 tasks are now blocked for ~`1000 ms`, causing `ulIdleWindows` to increment by `1` per cycle and `ulIdleTicks` to accumulate ~`1000` ticks per cycle (`~66%` CPU idle time). |
| **Distinct Priorities (Preemptive + Mutex)** | `5` | `1` (Preemptive) | `Task 2 (LedOff) = 3`<br>`Task 3 (Serial) = 2`<br>`Task 1 (LedOn) = 1` | [`q4_distinct_priorities_idle_hook.bin`](../binaries/q4_distinct_priorities_idle_hook.bin) | High-priority `Task 2` (`3`) and medium-priority `Task 3` (`2`) preempt low-priority `Task 1` (`1`) on their `1000 ms` / `100 ms` schedules, while Priority Inheritance boosts `Task 1` (`1 -> 3`) whenever `Task 2` blocks on `xLedMutex`. Whenever `Task 1` is blocked waiting on `xLedMutex` and both `Task 2` and `Task 3` are in `vTaskDelay()`, the idle task runs—producing distinct idle windows (`ulIdleWindows`) and `ulIdleTicks` proportional to the unutilized ~`1000 ms` off-window, while also reflecting `Task 2`'s extra `100 ms` post-release delay and independent `Task 3` wakeups. |

---

## 3. Discussion Questions

### (a) Can the IDLE Hook determine each instance in which a task is blocked?
**No — not individually for each task.**
- Because `prvIdleTask` runs at `Priority 0` (`tskIDLE_PRIORITY`), `vApplicationIdleHook()` only executes when **all** higher-priority application tasks (`Priority >= 1`) are simultaneously blocked (or suspended).
- **What it CAN detect:** Every contiguous interval where the entire application is blocked (via `ulIdleWindows` and `ulIdleTicks`), proving that all three tasks transitioned into the Blocked state (e.g., `Task 1` blocked on `xLedMutex` while `Task 2` and `Task 3` are blocked on `vTaskDelay()`).
- **What it CANNOT detect:** Single-task blocking events while another task is still `Ready` or `Running`. For example, when `Task 2 (LedOff)` wakes up during `Task 1`'s `500 ms` active busy-wait and blocks on `xLedMutex`, `Task 1` is still spinning in the `Running` state, so the Priority 0 idle task never runs and `vApplicationIdleHook()` cannot observe `Task 2`'s individual block transition. (Determining every individual task-block event requires kernel trace macros such as `traceBLOCKING_ON_QUEUE_RECEIVE` and `traceTASK_DELAY`.)

### (b) Will the IDLE Hook impact the operation of the tasks?
**Negligibly when implemented properly (non-blocking and O(1)), but it can severely impact tasks if misused:**
1. **Proper non-blocking O(1) hook (used here):** Our `vApplicationIdleHook()` only reads `xTaskGetTickCount()` and updates integer counters (~10–20 CPU cycles at 48 MHz, < 0.5 µs). Under preemptive scheduling (`configUSE_PREEMPTION = 1`), any task whose delay expires or whose mutex becomes available is immediately switched in by SysTick/PendSV preemption, so task timing impact is negligible.
2. **Risks if misused:**
   - **Never block inside `vApplicationIdleHook()`:** Calling `vTaskDelay()` or taking a mutex/queue with a non-zero timeout inside the idle hook violates FreeRTOS rules (`prvIdleTask` must always remain Ready) and can crash or stall the scheduler.
   - **Cooperative scheduling (`configUSE_PREEMPTION = 0`) latency:** Because `prvIdleTask` only yields after `vApplicationIdleHook()` returns (`configIDLE_SHOULD_YIELD = 1`), putting slow work (such as blocking UART prints) inside the hook delays every ready task until that iteration finishes.

---

## 4. Reflection: One Challenge & Future Prevention

- **Challenge Encountered:** Enabling `configUSE_IDLE_HOOK = 1` globally in `FreeRTOSConfig.h` caused linker failures (`undefined reference to vApplicationIdleHook`) in earlier lab applications (`q2_main.c` and `q3_main.c`) that did not implement the hook. Additionally, printing over UART inside `vApplicationIdleHook()` would distort system timing and flood the serial bus while idle.
- **How to Avoid It in Future:**
  1. Parameterize `configUSE_IDLE_HOOK` in `FreeRTOSConfig.h` via a build-time macro (`#ifndef ENABLE_IDLE_HOOK / #define ENABLE_IDLE_HOOK 0`), enabling it only in the specific PlatformIO environment (`-DENABLE_IDLE_HOOK=1`) that defines `vApplicationIdleHook()`.
  2. Keep `vApplicationIdleHook()` strictly non-blocking and lock-free—recording lightweight counters in RAM and deferring all UART formatting to a normal application task (`vTaskSerialStatus`).

---

## 5. Suggested Submission Summary (for Moodle Textbox)

> **GitHub Repository:** `<YOUR_GITHUB_REPO_URL>`  
> **Mechanism Selected:** **FreeRTOS IDLE Hook** (`configUSE_IDLE_HOOK = 1`, `vApplicationIdleHook()`), implemented in `src/app/q4_main.c` (`questions/q4_main.c`) and compiled for both Same Priorities (`q4_same_priorities_idle_hook.bin`) and Distinct Priorities (`q4_distinct_priorities_idle_hook.bin`).  
> **Discussion:** The IDLE hook **cannot** determine every individual instance in which a single task blocks (it only runs at Priority 0 when *all* tasks are simultaneously blocked, though it accurately counts every all-tasks-blocked window and idle CPU tick). When kept O(1) and strictly non-blocking, it has **negligible impact** on preemptive task operation, whereas slow or blocking calls inside the hook would delay wakeups or stall the idle task.  
> **Challenge & Future Fix:** Enabling `configUSE_IDLE_HOOK = 1` unconditionally in a shared `FreeRTOSConfig.h` broke linking for Q2/Q3 builds that do not define `vApplicationIdleHook()`. Guarding it with a per-environment build flag (`-DENABLE_IDLE_HOOK=1`) and keeping the hook purely counter-based (no UART I/O inside the hook) cleanly avoids this in future projects.
