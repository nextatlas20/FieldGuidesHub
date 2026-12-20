---
title: Field Power
category: Safety
author: noor
difficulty: intermediate
---

## Planning the power budget

Start with a table of every load, its current draw and the hours per day it
runs. Multiply current by hours to get ampere hours, add a margin for cold
weather and converter losses, then size the battery to cover two days without
sun. A generous estimate beats a heroic rescue in the field.

## Solar input

Panel rating is measured under ideal laboratory conditions. In the field,
dust, heat and shallow angles can cut output substantially. Tilt the panel
toward the sun, keep it clean and avoid partial shading, because a single
shaded cell can drag down a whole string. Angle the panel more steeply in
winter when the sun stays low.

## Charge control

Use a charge controller that matches the battery chemistry and the panel
voltage. Verify the absorption and float settings against the battery
datasheet. A controller that is too small will run hot; one that is too large
is wasteful. Mount it where airflow is good and where the status lights can be
seen during the daily check.

## Daily checks

Read the battery voltage and the charge controller counters each morning.
Record them in the log. A gradual decline over several days points to a
failing panel or a load that was left switched on. A sudden drop points to a
loose connection or a tripped protection device.

## Common mistakes

The most common planning error is to size the battery from the panel rating
rather than from the load table. A panel that produces plenty of energy on a
sunny day still leaves the battery flat after two cloudy days. Another mistake
is ignoring converter losses, which can quietly consume a fifth of the stored
energy. Measure the real current draw of each load with a meter instead of
trusting the label, especially for radios and lights.

## Safety

Keep the battery in a ventilated enclosure away from sparks, and fuse every
positive run close to the battery terminal. Never parallel packs of different
age or chemistry. Disconnect the panel before servicing the controller.
