# Project validation reports and runbooks

The pump, sensor and conveyor results come from simulations. The thermal results come from an Excel model replay. The CSVs are the original exported simulation outputs.

## Duplex pump validation report

The second missed run-feedback check marks Pump 1 unavailable and commands Pump 2 on scan 3. Pump 2 confirms running on scan 4. The model also stops both commands when both pumps fail or the floats disagree. Six automated checks passed.

[Original scan trace](duplex-scan-evidence.csv) · [Failover capture](duplex-failover.png)

## Duplex pump runbook

Open `index.html` from the project repository and select **Duty pump fails**. Click **Next scan** four times. Confirm that the command switches on scan 3 and that Pump 2 feedback appears on scan 4 while the alarm remains active. Run `node --test model.test.cjs` for the controller checks and `node generate-evidence.cjs` to rebuild the trace. [Project repository (private)](https://github.com/kusalya13/duplex-sump-pump-controller)

## Thermal monitor validation report

All 10 steps in the combined workbook test matched the expected states. At 44°C the model reports Warning on the way up and retains Alarm on the way down after reaching 45°C. A separate startup test recorded a fault after three seconds without a valid input, followed by recovery when a 30°C reading arrived.

[Original Excel workbook](https://github.com/kusalya13/thermal-monitor-controller/blob/main/Thermal%20Monitor%20V1.xlsx) · [Hysteresis diagram](thermal-hysteresis.svg)

## Thermal monitor runbook

Open the workbook in Excel and go to **Full Controller Test**. Follow the rows in order and compare the expected and observed controller states. Check the two 44°C cases and the response to missing readings. [Test notes in the project README](https://github.com/kusalya13/thermal-monitor-controller#readme)

## Sensor fault validation report

In the simulated 24 V circuit, the healthy load reads 23.92 V and the high-resistance feed case reads 11.07 V. Both supply loss and open return read close to 0 V across the load. The individual terminal readings relative to ground distinguish the two cases.

[Original voltage readings](sensor-voltage-evidence.csv) · [Results chart](sensor-fault-results.svg)

## Sensor fault runbook

Use Node.js 20 or later. Run `node --test`, then `node report.cjs` from the project directory. Compare the supply-loss and open-return rows using both terminal readings and the differential load voltage. This is a steady-state model with one scripted fault per case. [Project repository (private)](https://github.com/kusalya13/sensor-fault-bench)

## Factory line validation report

The five-item input log contains two scripted jams. The 3-second timeout detected both jams with 1-second delays and triggered two false alarms. The 5-second timeout detected the sustained jam in 3 seconds, missed the shorter jam and triggered no false alarms. Five automated checks passed.

[Original input events](conveyor-input-evidence.csv) · [Per-item results](conveyor-results.csv) · [Comparison chart](factory-line-results.svg)

## Factory line runbook

Run `python factory_line_auditor.py` to replay the same event log at both settings and regenerate the output CSV. Run `python -m unittest -v` for the automated checks. Compare items C and D in both runs. Item D exits at the 5-second deadline, which clears the timer before the alarm can fire.
