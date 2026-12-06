# WEG PLC200 / CFW300 Light Tower Demo

Companion project for Inverter Drive Supermarket’s YouTube tutorial [Build a Complete PLC System From Scratch — WEG PLC200 + CFW300 + Stack Light Tutorial](https://youtu.be/Y9amBFoq7po). The tutorial builds a WEG Programming Suite (WPS) project for automatic and manual motor control, drive-running feedback, simulated fault handling and a three-colour light tower. Use this repository to follow along or inspect the finished ladder.

## Open the project in WPS

1. Clone the repository or download and extract it using **Code → Download ZIP** on GitHub. Keep the `configuration`, `PLC200` and `CFW300` folders together.
2. In WPS 3.10, choose **Open Configuration** and select the extracted or cloned project folder. The project tree shows PLC200 v1.7.X and CFW300 v1.1X device profiles. [WEG WPS quick start](https://updates.weg.net/wps/310/help/en_US/wpshelp_quick_start_welcome_window.html)
3. Expand **PLC200 → Program → Source Code → Main Ladder** to follow rungs 1–17. The editable PLC source is also in [Main Ladder.xdd](PLC200/ladderdiagram/Main%20Ladder.xdd).

## Tutorial bench setup

The video uses a PLC200, a CFW300 and motor, a MOD7 relay expansion module in the PLC’s first expansion position, a 24 V DC light tower and supply, and a pendant with Start, Stop, Fault Simulation, Reset Fault and Manual Mode controls. The MOD7 switches the lights because the tower’s specified inrush is higher than the PLC’s built-in output rating. Check the ratings for your own tower and switching hardware. [WEG PLC200 expansion module reference](https://static.weg.net/medias/downloadcenter/hf0/ha0/WEG-PLC200-user-manual-v1.00.xx-10012107605-en.pdf#page=32)

- **Light tower.** MOD7 relay outputs 1, 2 and 3 switch green, amber and red respectively. The relay commons take 24 V DC and the light tower returns to the supply’s 0 V.
- **Drive.** PLC `DO1` supplies the run command to CFW300 `DI1`, with a common 0 V reference. The CFW300’s `DO1` relay switches the 24 V feedback signal to PLC `DI6`.
- **Pendant.** Use the input assignments below. The physical Stop button is normally closed, so `DI2` is high with the button released and goes low when the contact opens. A low `DI2` removes the PLC’s run request.

### CFW300 settings to check online

| Setting | Tutorial setup |
| --- | --- |
| `DI1` input function (`P263`) | **Run/Stop**. |
| Digital input polarity (`P271`) | **PNP** for `DI1`. |
| `DO1` relay function (`P275`) | **Run**. The tutorial changes this from **No Fault** so PLC `DI6` tracks the drive’s run status. |
| Run/Stop command source and stop mode | The active Local/Remote command source must accept the digital input. The tutorial uses ramp-to-stop and relies on Run feedback remaining on through the ramp. |

The repository’s CFW300 parameter file has no saved parameter entries. Read the installed drive online in WPS and confirm its settings before testing. [WEG CFW300 programming manual](https://static.weg.net/medias/downloadcenter/h87/hbc/WEG-CFW300-programming-manual-10007849716-en.pdf#page=10)

## PLC digital I/O

The states below are PLC logic values. Check terminal assignments and electrical polarity against the actual wiring.

| PLC tag | Direction | Function in the ladder |
| --- | --- | --- |
| `DI1` | Input | Start request. A value of 1 requests run in either mode when the other run conditions are met. |
| `DI2` | Input | Stop permissive. A value of 1 allows run. A value of 0 drops the manual request and clears the automatic run latch. |
| `DI3` | Input | Pendant Fault Simulation button. A value of 1 sets `Fault_Latch`. |
| `DI4` | Input | PLC fault reset request. A value of 1 clears `Fault_Latch` only while `DI3` is 0. |
| `DI5` | Input | Mode selection. A value of 1 selects manual and 0 selects automatic. |
| `DI6` | Input | Drive-running feedback. The ladder copies this value to `Running`. |
| `DO1` | Output | Run request to the drive. |
| `DO101` | Output | Green light via MOD7 relay 1. |
| `DO102` | Output | Amber light via MOD7 relay 2. |
| `DO103` | Output | Red light via MOD7 relay 3. |

## Run and stop behaviour

- **Manual mode.** With `DI5 = 1`, the PLC clears `Run_Latch`. `Manual_Run` stays true while `DI1` and `DI2` are both 1 and `Fault_Latch` is clear. This is hold-to-run using the drive’s standard Run/Stop input. Releasing Start drops the run request and the drive stops according to its configured stop mode.
- **Automatic mode.** With `DI5 = 0`, `DI1 = 1` and `DI2 = 1` set `Run_Latch` if `Fault_Latch` is clear. Releasing `DI1` leaves the latch set. The latch clears when `DI2` goes to 0, a fault is latched or manual mode is selected.
- **Drive command.** `DO1` is on when either `Run_Latch` or `Manual_Run` is true and `Fault_Latch` is clear. Drive-running feedback is separate and does not gate the run command.

The start request is level-sensitive. If `DI1` stays high, `DO1` can energise when the stop permissive returns, the PLC fault latch clears or the mode changes, provided the selected mode's run conditions are satisfied. The ladder shows no requirement for a fresh start press in those cases.

## Fault latch and reset

The pendant’s Fault Simulation button is the source of `DI3` on the tutorial bench. It sets `Fault_Latch`, which clears the automatic run latch, inhibits `DO1` and enables the red light to flash. When `DI3` returns to 0, the fault remains latched until `DI4 = 1`. Reset has no effect while `DI3` is 1. A held reset input can clear the latch as soon as `DI3` clears. The pendant reset clears the PLC latch only. The drive relay in this demo supplies Run feedback.

## Light tower

| Light | Ladder condition | Indication |
| --- | --- | --- |
| Green | `Running` | Steady while drive-running feedback `DI6` is high. |
| Amber | `Manual_Mode OR (Stopping AND Flash)` | Steady in manual mode. Flashes during automatic stopping. |
| Red | `Fault_Latch AND Flash` | Flashes while the PLC fault is latched. |

`Stopping` is true when the PLC is in automatic mode, `Run_Latch` is clear and `DI6` still reports running. It clears when the feedback drops, manual mode is selected or a run request sets the latch again. This is a command/feedback indication. It does not measure the deceleration ramp or prove that the motor has stopped.

The lamp outputs can overlap. Green remains on while automatic stopping is indicated. If a fault clears the automatic latch while running feedback stays high, amber and red flash together and green stays on until feedback drops. In manual mode, amber remains steady even during a fault and can be on alongside flashing red.

## Flash timing

Rungs 11 and 15–17 enable the shared `Flash` bit whenever `Stopping` or `Fault_Latch` is true. Starting from a cleared `Flash` bit, `TON_INST_0` times the off interval and sets `Flash`. `TON_INST_1` then times the on interval and clears `Flash`. Both TONs use `PT = 500` with the 1 ms timebase, giving a nominal 500 ms off, 500 ms on and a 1 s cycle (about 1 Hz). With neither condition active, rung 17 clears `Flash`. Actual output timing depends on the PLC scan and output update. [WEG PLC200 TON reference](https://updates.weg.net/wps/310/help/en_US/plc200_hardwaretimerton_about.html)

## Safety and unverified configuration

This demo provides ordinary run/stop control and status indication. Use a separately engineered and validated safety system for emergency stopping, hazardous-motion prevention and isolation. A dark lamp, a dropped `DO1` command or a cleared `DI6` signal does not establish safe standstill or electrical isolation. [WEG CFW300 installation guide](https://static.weg.net/medias/downloadcenter/h78/hbe/WEG-CFW300-installation-guide-parameter-reference-10007423436-en-es-pt-zh.pdf)

The wiring and drive settings above describe the tutorial bench. Verify the following against your installation before energising the drive.

- PLC and drive terminal assignments, signal polarity and commons, the output hardware behind `DO101`–`DO103`, and light-tower supply and load ratings.
- CFW300 command source, Run feedback during deceleration, and the drive’s fault-reset and restart settings.
- Motor and speed-reference settings, stop method and ramp times, installed firmware, and PLC startup and latch-retention behaviour after a power cycle.

## Functional checks

In WPS, select the PLC200 resource and use **Build** to compile the ladder. When the equipment has been made safe for transfer, use **Download** to send the program to the PLC. The video transfers the compiled ladder and configures the CFW300 parameters separately. Start the checks in a setup where the motor cannot move and use online monitoring to observe the PLC inputs, internal bits and outputs.

| Check | Expected PLC behaviour |
| --- | --- |
| Select automatic, keep the stop permissive high, then pulse start. | `DO1` stays on after start is released. Removing the stop permissive clears `Run_Latch` and drops `DO1`. |
| Simulate running feedback during and after an automatic stop request. | With feedback still high after the latch clears, green stays on and amber flashes. With feedback low and no fault, both go out. |
| Assert fault, try reset while fault is active, then clear the fault input and request reset. | `DO1` drops and red flashes. The latch survives the first reset attempt and clears when `DI3 = 0` and `DI4 = 1`. |
| Select manual, keep the stop permissive high, then assert and release start. | `DO1` follows the start request and amber stays on. |
| Keep start high while clearing a fault or restoring the stop permissive, with all other run conditions met. | `DO1` can re-energise without a new start transition. |
