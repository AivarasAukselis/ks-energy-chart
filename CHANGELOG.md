# Changelog

Each version's section becomes its release notes, which Kiosk Satellite shows before an update.

## v1.2.1 - 2026-12-30

- **Fixed: "The price lists are too large for one update" and an empty chart.** Price predictions can run for five days, and all of them were sent to the kiosk. Now only the hours the chart can show are sent, in a shorter form.

## v1.2.0 - 2026-12-20

- **Predicted prices look different from published ones.** Slots that Solar & Battery Payback marks as predicted (from v1.7.0, for example from EPEX Predictor) are drawn as hatched bars with a dotted sell line, on a tinted stretch labelled **Predicted**. The cheapest or dearest label on a predicted hour is outlined and starts with ≈, the tap-for-details box says "predicted", and the legend gets a **Predicted** entry while there are any.
- **Tomorrow shows before 13:00.** With **Time span** on *Today, and tomorrow once known*, predicted prices count as known, so tomorrow appears in the morning and switches to the published prices when they come out.
- New setting **Show predicted prices** (on). Turn it off to show published prices only, as before.

## v1.1.0 - 2026-12-09

Needs Kiosk Satellite 2026.12.10 or newer.

- **Price colors are back.** Set your own thresholds and colors under **Price colors**, lowest first. The bars and the **Buy now** dot use them; left empty, the card keeps blue below 0, then green, light green, yellow, orange and red.

## v1.0.1 - 2026-12-09

- Installs on Kiosk Satellite 2026.12.3 and newer. The **Price colors** setting needs 2026.12.10 and was left out.

## v1.0.0 - 2026-12-09

First release: buy price bars, sell price as a step line, solar forecast and production for today and tomorrow.
