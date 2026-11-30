# Elevator Speed Limiter Verification Report

限速器校验报告 (Elevator Speed Limiter / Overspeed Governor Verification Report)

A single-file web app for filling in, checking and exporting elevator
overspeed-governor verification reports. Open `index.html` in a browser, or
wrap it in an Android WebView app (the released Android app does exactly
that: the report form is a WebView around this file).

Version: **2.8**

## What it does

- Fill in a verification report: unit, elevator number, governor model and
  number, rated speed, rope diameter, safety-gear type, and the three
  measured tripping speeds (electrical switch up / down, mechanical).
- After selecting a rated speed, the app shows the qualified range for the
  mechanical and electrical tripping speeds, based on the built-in rules
  (mechanical tripping speed ≥ 115% of rated speed, up to the limit for the
  safety-gear type; the electrical switch must act before / no later than
  the mechanical trip, depending on the rated speed).
- One-click text recognition: paste report data in `项目：内容` format
  (for example `电梯编号： L8`, `第一次： 1.149、1.143、1.152`) and the app
  fills the matching fields, including batch reports.
- Automatic pass/fail judgement (reference only), problem description and
  conclusion auto-fill, signatures, and export to Word (`.docx`) and CSV.
- Saved reports, history search, and batch export as a ZIP of `.docx` files.

Rated speeds: 1.0, 1.6, 1.75, 2.0, 2.5, 3.0 m/s.
Governor models: OL35, PB73.3.

## Use

1. Open `index.html` in a modern browser (Chrome, Edge, Safari).
2. First time: open **设置** (Settings) and fill in the defaults
   (unit, contacts, rated speed, inspector, reviewer, licence number, …),
   then save.
3. Fill in a report, or paste text into **一键识别录入** and click
   **识别并自动填入**.
4. Check every recognised / entered value before saving or exporting.
   Measured speeds must be real measurements — the app shows the qualified
   range for reference, it never invents a measured speed.

## Android

The Android app is a WebView wrapper around `index.html`, with a small
native bridge (`AndroidFiles`) for saving / opening / sharing exported
files on the device. The wrapper source is not in this repository yet;
this repository publishes the report app itself (`index.html`, version 2.8).

To install the released APK, uninstall any build signed with a different
key first and back up saved reports, because uninstalling deletes the
app's local data.

## Notes / risks

- Text recognition is a helper, not a substitute for checking. Always
  verify the recognised values, their order and the field they landed in.
- Reports are only as good as the measurements entered. Final conclusions
  must follow the applicable standards in force and the inspector's own
  judgement.
- Back up important reports regularly.

## License

MIT — see [LICENSE](LICENSE).
