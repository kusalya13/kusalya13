# Kusalya Thathsarani

**Electrical Engineering · Industrial Automation · Control Systems**

I studied Physical Science at A/L and I’m interested in industrial automation and electrical troubleshooting. I explore those interests through small simulations, from testing what happens when a pump fails to start to tracing why a sensor loses voltage. Each project includes the result I used to check the model.

## Engineering portfolio

### Duplex Sump Pump Controller

![Tool — JavaScript](https://img.shields.io/badge/Tool-JavaScript-215dcc?style=flat) ![Focus — Pump failover](https://img.shields.io/badge/Focus-Pump%20failover-7435bd?style=flat) ![Tests — 6 passed](https://img.shields.io/badge/Tests-6%20passed-198754?style=flat)

![Pump 2 running while the Pump 1 unavailable alarm stays active](duplex-failover.png)

**PLC-style browser simulation.** The standby pump takes over after two missed run-feedback checks. The scan trace shows Pump 2 running while the Pump 1 alarm stays active. Six automated checks cover alternation and faults.

[Failover screenshot](duplex-failover.png) · [Scan-by-scan CSV (private repo)](https://github.com/kusalya13/duplex-sump-pump-controller/blob/main/results.csv) · [Automated checks (private repo)](https://github.com/kusalya13/duplex-sump-pump-controller/blob/main/model.test.cjs) · [Validation report and original data](project-validation.md#duplex-pump-validation-report) · [Runbook](project-validation.md#duplex-pump-runbook)

---

### [Thermal Monitor V1](https://github.com/kusalya13/thermal-monitor-controller)

![Tool — Excel](https://img.shields.io/badge/Tool-Excel-215dcc?style=flat) ![Focus — Alarm hysteresis](https://img.shields.io/badge/Focus-Alarm%20hysteresis-7435bd?style=flat) ![Checks — 10 matched](https://img.shields.io/badge/Checks-10%20matched-198754?style=flat)

![Thermal Monitor V1 hysteresis showing Warning at 44°C on the way up and Alarm at 44°C on the way down](thermal-hysteresis.svg)

**Temperature control simulation.** At 44°C the model can be in Warning or Alarm, depending on whether it already reached 45°C. All 10 steps in the combined test matched the expected states, including loss and recovery of sensor readings. The repository includes the workbook and test notes.

[Hysteresis diagram](thermal-hysteresis.svg) · [Excel workbook and test notes](https://github.com/kusalya13/thermal-monitor-controller) · [Validation report and original data](project-validation.md#thermal-monitor-validation-report) · [Runbook](project-validation.md#thermal-monitor-runbook)

---

### 24 V Sensor Fault Bench

![Tool — JavaScript](https://img.shields.io/badge/Tool-JavaScript-215dcc?style=flat) ![Focus — Fault isolation](https://img.shields.io/badge/Focus-Fault%20isolation-7435bd?style=flat) ![Evidence — 4 simulated cases](https://img.shields.io/badge/Evidence-4%20simulated%20cases-198754?style=flat)

![Simulated load voltage for healthy, supply-lost, open-return, and high-resistance conditions](sensor-fault-results.svg)

**Virtual 24 V circuit.** The healthy case gives 23.92 V across the load. A lost supply and an open return both read close to 0 V across the load. Measuring both terminals relative to ground helps distinguish those two faults.

[Voltage results chart](sensor-fault-results.svg) · [Scenario readings CSV (private repo)](https://github.com/kusalya13/sensor-fault-bench/blob/main/evidence/results.csv) · [Validation report and original data](project-validation.md#sensor-fault-validation-report) · [Runbook](project-validation.md#sensor-fault-runbook)

---

### Factory Line Auditor

![Tool — Python](https://img.shields.io/badge/Tool-Python-215dcc?style=flat) ![Focus — Conveyor fault detection](https://img.shields.io/badge/Focus-Conveyor%20fault%20detection-7435bd?style=flat) ![Tests — 5 passed](https://img.shields.io/badge/Tests-5%20passed-198754?style=flat)

![Conveyor replay results comparing jams detected, false alarms, and detection delay](factory-line-results.svg)

**Python event replay.** On the same simulated conveyor log, the 3-second timeout detected both jams but produced two false alarms. The 5-second timeout produced no false alarms and missed the shorter jam. Five automated tests passed.

[Timeout comparison chart](factory-line-results.svg) · [Item-by-item CSV results](conveyor-results.csv) · [Validation report and original data](project-validation.md#factory-line-validation-report) · [Runbook](project-validation.md#factory-line-runbook)


---

### [Werkstatt Log](https://github.com/kusalya13/werkstatt-log)

**Workshop maintenance tracker.** A browser app for registering equipment, scheduling inspections, reporting faults and recording repairs. In the demo, reporting a fault adds it to the open-fault count. Closing the repair clears the fault and keeps both events in the service history.

[Source code and demo walkthrough](https://github.com/kusalya13/werkstatt-log#demo-walkthrough)
