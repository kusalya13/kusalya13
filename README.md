# Kusalya Thathsarani

I'm interested in how controllers respond when a sensor reading changes or goes missing. These projects are where I explore that question.

## Projects

### [Thermal Monitor V1](https://github.com/kusalya13/thermal-monitor-controller)

**Temperature controller simulation · Excel**

At 44°C my model can be in Warning or Alarm, depending on whether it has already reached 45°C. Testing that difference helped me understand why hysteresis matters. I also checked how the controller reacts when readings stop and how it recovers when they return.

All 10 steps in the combined Excel test matched the expected states. The repository includes the workbook and test notes.

### Factory Line Auditor · In progress

**Virtual conveyor fault detection · Python**

I'm starting with a rule that checks whether a simulated conveyor reports a jam on time. Next, I want to replay the same event log with 3-second and 5-second timeouts to see how each setting affects false alarms and detection delay.
