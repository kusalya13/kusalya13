# Kusalya Thathsarani

**Electrical engineering · Industrial automation · Control systems**

I'm interested in how controllers respond when a sensor reading changes or goes missing.

## Engineering portfolio

![Duplex sump simulation showing Pump 2 running while the Pump 1 alarm stays active](duplex-failover.png)

### Duplex Sump Pump Controller

*PLC-style browser simulation · JavaScript*

Pump 1 misses two consecutive run-feedback checks, so the controller marks it unavailable and commands Pump 2. The screenshot shows Pump 2 running on scan 4 while the Pump 1 alarm stays active. Six automated tests cover failover, pump alternation and fault handling.

### [Thermal Monitor V1](https://github.com/kusalya13/thermal-monitor-controller)

*Temperature controller simulation · Excel*

At 44°C the model can be in Warning or Alarm, depending on whether it already reached 45°C. All 10 steps of the combined test matched the expected states, including loss and recovery of sensor readings. The repository includes the workbook and test notes.

### Factory Line Auditor · In progress

*Virtual conveyor fault detection · Python*

The next test will replay the same conveyor event log with 3-second and 5-second timeouts to compare false alarms and detection delay.
