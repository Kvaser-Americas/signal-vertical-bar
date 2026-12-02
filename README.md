# Signal Vertical Bar for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.0.1**

Monitor a decoded CAN signal on a vertical scale with a moving slider and numeric readout. Choose DBC, automatic, or manual ranges, apply an optional blue-to-red gradient, and configure an above/below threshold alarm.

[![Download Signal Vertical Bar 1.0.1](assets/download-signal-vertical-bar.svg)](https://github.com/Kvaser-Americas/signal-vertical-bar/releases/download/v1.0.1/canking-signal-vertical-bar-1.0.1.tgz)

**Click the green button to download the extension.** Save `canking-signal-vertical-bar-1.0.1.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![Signal Vertical Bar in Kvaser CanKing showing EngineSpeed at 10,778 on a manual scale from 0 to 13,000, with a blue-to-red gradient and a moving horizontal slider.](assets/signal-vertical-bar.png)

*Example display using a manual range and optional gradient. The screenshot shows the measurement offline with a displayed value; the alarm is off.*

## Requirements

- Kvaser CanKing 7 with extension installation and decoded DBC signal support.
- A DBC containing the signal you want to display, loaded in the measurement setup.
- The DBC database node connected to the applicable CAN source in CanKing.
- A running measurement with matching CAN traffic for live updates.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The screenshot shows CanKing 7.6.1. The included package documentation identifies CanKing API 7.5.1 as the development baseline and describes compatibility handling for CanKing 7.5.1. A minimum supported CanKing version has not been independently verified here.

## Install

1. Click **Download Signal Vertical Bar** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-signal-vertical-bar-1.0.1.tgz`.
5. Add or open the **Signal Vertical Bar** workspace view.
6. Load your DBC in the measurement setup and connect its database node to the applicable CAN source.
7. Select a signal and start the measurement.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Decoded signal selection:** Select a signal from DBCs loaded in the measurement setup.
- **Vertical display:** Follow a moving slider between the configured minimum and maximum, alongside the numeric value and signal name.
- **Optional color gradient:** Apply a blue → cyan → amber → red bar gradation.
- **Flexible ranges:** Use DBC limits, automatic live scaling, or manually entered minimum and maximum values.
- **Threshold alarms:** Configure an alarm above or below a selected value. During an alarm, the display background stays black with bright red indicators.
- **Adjustable font size:** Select 10–24 pixels for the value, unit, signal name, scale labels, and alarm text.
- **Reset auto scale:** Clear the automatic-range sample history.
- **Persistent settings:** Retain signal, range, gradient, alarm, font size, and settings-panel configuration.
- **Workspace handling:** Retain the selected channel across workspace switches and repaint when the view is restored or resized.

## Version 1.0.1

Adds a persistent 10–24-pixel font-size selector for the value, unit, signal name, scale labels, and alarm text.

Version 1.0.0 introduced the moving slider, optional gradient, DBC/automatic/manual ranges, threshold alarms, and persistent settings.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
