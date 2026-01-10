---
title: Antenna Tuning
category: Hardware
author: tomas
---

## Choosing a length

Antenna length is a compromise between efficiency and portability. A quarter
wave radiator works well when the ground plane is large and the mounting point
is clear. Shorten the element only after you have a way to measure the match;
guessing usually produces a poor result.

## Measuring the match

Connect the antenna to an analyser through a short, known cable and sweep the
band of interest. Note the frequency where the reflected power is lowest. If
the minimum is far from the intended channel, adjust the element length in
small steps and repeat. Keep your hands and body away from the element during
the sweep; they detune the antenna and make the reading unstable.

## Mounting and routing

Route the feed line away from metal surfaces and power cables. A feed line that
runs parallel to a mast for a long distance becomes part of the antenna and
changes the pattern in ways that are difficult to predict. Use a choke or a
few ferrite beads near the feed point when the cable must leave at a sharp
angle.

## Field verification

After mounting, confirm communication at the edge of the intended range. A good
analyser reading does not guarantee a good link, so test with the radios you
will actually use. Log the final length, the mounting height and the measured
match so the next team can reproduce the setup.
