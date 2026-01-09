---
title: Signal Filtering
category: Software
author: priya
difficulty: advanced
---

## Goal

Signal filtering removes the noise that masks the measurement you care about
without distorting the signal itself. This guide describes the passive filters
we keep in the field kit and the situations where each one helps.

## Low pass filters

A low pass filter passes slow changes and attenuates fast ones. Use it when a
sensor signal is steady but noisy, for example a temperature probe on a long
cable. The cutoff frequency should sit above the fastest real change you need
to observe and well below the noise band you want to suppress. A simple RC
filter is usually enough for field measurements.

## High pass filters

High pass filters do the opposite: they remove slow drift while preserving
fast events. They are useful for vibration and acoustic work where the sensor
baseline wanders over minutes but the events of interest happen in
milliseconds. Keep in mind that a high pass stage also removes genuine slow
changes, so verify the time constant against the physics of your experiment.

## Practical checks

Before adding a filter, confirm that the noise is electrical rather than
mechanical. Tap the bench gently and watch the trace; if the noise changes,
the problem is mounting, not filtering. Measure the filter response with a
known square wave so you know exactly what the circuit does before trusting
it with a real measurement.

## Documenting the setup

Record the component values, the measured cutoff and a before and after trace
in the team notebook. A filter that cannot be reproduced is worse than no
filter at all.
