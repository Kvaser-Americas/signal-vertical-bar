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

## Quick start

1. Choose a decoded channel under **Signal**.
2. Choose a **Range** mode:
   - **DBC range:** Use the declared signal limits. If the DBC limits are unusable, such as `[0|0]`, the extension falls back to the physical raw range.
   - **Automatic range:** Scale using the newest 500 values. Use **Reset auto scale** to clear that history.
   - **Manual range:** Enter **Minimum** and **Maximum** values. The maximum must be greater than the minimum.
3. Toggle **Blue-to-red gradient** to change the coloring.
4. Select a **Font size** that fits your workspace.
5. Leave **Alarm** off or configure an above/below threshold.
6. Start the measurement and watch the slider follow the signal.
7. Hide the settings panel when you want more display space.

## Troubleshooting and limitations

**No signals available:** Confirm a DBC is loaded and its database node is connected to the correct CAN source.

**Value or slider is not changing:** Confirm the measurement is running and the selected signal matches incoming traffic. A displayed value alone does not confirm that the measurement is live.

**Scale is unexpected:** Check the DBC’s limits, try manual mode, or reset the automatic-range history. Manual mode requires the maximum to exceed the minimum.

**A red indicator appears:** Check the configured alarm threshold. With the alarm off, the optional color gradient simply represents position within the selected range; it does not indicate an alarm.

This is example software for self-service use. Values and units depend on your DBC and source configuration. Validate your setup and results for your application. The on-screen alarm is a display feature, not a safety interlock.

## Version 1.0.1

Adds a persistent 10–24-pixel font-size selector for the value, unit, signal name, scale labels, and alarm text.

Version 1.0.0 introduced the moving slider, optional gradient, DBC/automatic/manual ranges, threshold alarms, and persistent settings.

## Feedback and product support

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, range/alarm settings, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential databases, traffic, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
