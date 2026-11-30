# Kusalya Thathsarani

**Electrical Engineering · Industrial Automation · Control Systems**

I studied Physical Science at A/L. I use simulations to learn how controllers respond when a sensor reading changes, a signal goes missing, or a machine fails to start.

| Focus | What I work on |
| --- | --- |
| Industrial automation | Pump sequencing, standby takeover, and alarms |
| Electrical diagnostics | Virtual 24 V circuits and sensor fault isolation |
| Control and testing | Hysteresis, fault recovery, and repeatable test cases |

## Engineering portfolio

### Duplex Sump Pump Controller

![Pump 2 running while the Pump 1 unavailable alarm stays active](duplex-failover.png)

**JavaScript · PLC-style simulation**

The standby pump takes over after two missed run-feedback checks. The scan trace shows Pump 2 running while the Pump 1 alarm stays active. Six automated checks cover alternation and faults.

### [Thermal Monitor V1](https://github.com/kusalya13/thermal-monitor-controller)

![Thermal Monitor V1 hysteresis example showing warning at 44 degrees on the way up and alarm at 44 degrees on the way down](thermal-hysteresis.svg)

**Excel · Temperature control**

At 44°C the model can be in Warning or Alarm, depending on whether it already reached 45°C. All 10 steps in the combined test matched the expected states, including loss and recovery of sensor readings. The repository includes the workbook and test notes.

### 24 V Sensor Fault Bench

![Simulated load voltage for healthy, supply-lost, open-return, and high-resistance conditions](sensor-fault-results.svg)

**JavaScript · Circuit simulation**

The healthy case gives 23.92 V across the load. A lost supply and an open return both read close to 0 V across the load. Measuring both terminals relative to ground helps distinguish those two faults.

### Factory Line Auditor · In progress

![Planned comparison of 3-second and 5-second conveyor alarm timeouts](conveyor-test-plan.svg)

**Python · Virtual conveyor fault detection**

The next test will replay the same event log with 3-second and 5-second timeouts to compare false alarms and detection delay.
