---
title: Sensor Calibration
category: Software
author: mira
difficulty: intermediate
---

## Why calibration matters

Every sensor has an offset, a gain error and some drift. Raw readings are
rarely the physical quantity you care about. Calibration is the process of
comparing the sensor against a trusted reference and recording the correction
that must be applied later.

## Two point calibration

The simplest reliable method is a two point calibration. Measure a known low
reference and a known high reference with your sensor, then fit a straight
line through the two readings. The slope corrects the gain and the intercept
corrects the offset. Choose two points that bracket the range you actually
use; extrapolating far beyond the calibrated span invites trouble.

## Recording the result

Write down the reference values, the raw readings, the ambient temperature and
the time of day. Store the calibration coefficients next to the device so the
next person can apply them without guessing. If the device has non volatile
memory, load the coefficients there and also keep a copy in the team notebook.

## Checking drift

Repeat the low reference at the end of the session. If the reading has moved
by more than a few percent, the sensor may be thermally drifting or the
connection may be intermittent. Re-seat the wiring and let the assembly reach
thermal equilibrium before calibrating again. Frequent recalibration is a sign
of a mechanical or environmental problem, not a software one.

## Common pitfalls

Do not calibrate a sensor while the assembly is still warming up or cooling
down. Thermal gradients produce readings that drift during the procedure and
the resulting coefficients will be wrong. Avoid using a reference that is
itself uncalibrated, because you will simply copy its error. Finally, write
the units on every number you record; mixing millivolts and volts is an easy
mistake that has ruined more than one field campaign.

## Acceptance check

After applying the coefficients, verify the sensor at a third independent
point in the middle of the range. A residual error inside the tolerance stated
in the datasheet means the calibration is good enough for field work.
