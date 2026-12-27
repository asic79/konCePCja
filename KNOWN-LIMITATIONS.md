# This fork, and what it still gets wrong

This is [ikari-pl/konCePCja](https://github.com/ikari-pl/konCePCja) with the Amstrad Plus / GX4000 fixes that are waiting for
review upstream, one commit each.  It is **temporary**: as upstream merges each pull request, its commit is dropped here,
and once all are in, this fork goes back to plain upstream.  Report emulator bugs upstream; this file lists only what is
known about the Plus fixes and their limits.

Everything below was measured on a real GX4000 (test cartridges photographed or filmed on a CRT/OSSC), and where useful
compared with AceDL.

## The commits on top of upstream (synced with upstream master 2974cc6, 6.14.0, 2026-12-27)

| Commit | Upstream |
|---|---|
| A CPU write to sprite RAM loses the sprite's pixels on screen | #253, PR #255 |
| The sound DMA reads RAM, not a ROM paged over its list | #256, PR #257 |
| A sprite's Y is the CRTC frame line, not a monitor row | #258, PR #259 |
| A Fast batch exit leaves its last cell to the per-cycle tier | #262, PR #264: fixed upstream on its own (6dd3a41, d08af07); the fork keeps only #264's test, which passes on upstream's code |
| Breakpoints keep the Fast tier (one breakpoint made it ~22x slower) | #263, PR #265 |
| `regs asic` reports the Plus split registers (&6801-&6803) | PR #268 |
| Channel B is mixed at 45 % of A and C, as the boards' 10K and 22K resistors do (not Plus only; from the service manuals and by ear, not measured) | PR #283 |

Every earlier fix of this fork (PRs #218 to #247) is merged upstream; their reviewed forms are what this fork now carries.
The test options (vector bug models, VSYNC log) are no longer here.

## Known limitations

**1. How the sound DMA and the CPU share the AY.**  A GX4000's DMA does not slow the CPU (a timed loop drew a straight
stripe on every line while the DMA played), and here it no longer does either (PR #247).  So the CPU and the DMA can both
reach the AY in the same moment: a CPU read of the AY (the joypad) that fell between the DMA's register select and its
write would read the DMA's register.  The emulator makes the DMA wait while the CPU has an I/O cycle on the PPI.  How the
real ASIC keeps the two apart is not known: this is a model, not a measurement.

**2. When a DMA channel's interrupt arrives.**  On a GX4000 a channel's INT comes later in the line than here: about 2 us
later with one channel's instruction on the line, and about 9 us later again when another channel runs a LOAD first.  So
its time in the line moves with what the DMA plays.  The emulator gives a fixed, earlier time (upstream issue #241).  Code that waits for a DMA
interrupt with a short margin can work here and fail on the hardware.  (AceDL's interrupts come late, as the GX4000's.)

**3. Programs run a little faster than on a GX4000, cause not found.**  A starfield that keeps up here falls behind on
the GX4000 from its first frames (and in AceDL), even with the DMA taking no CPU time.  Until this is found, treat a frame
budget that only just fits here as not fitting.

**4. The vectored interrupt bug is not modelled.**  A GX4000 sometimes gives vector +4 instead of +6 for the raster
interrupt in IM 2: a program with only the +6 slot set crashed within seconds on the hardware; with +4 set as well it
ran.  The emulator always gives +6 (upstream issue #260); when and how often the real ASIC does it is not known.  Fill every
vector slot your interrupts can use.

**5. When the soft scroll is taken for a line.**  The emulator takes the horizontal soft scroll once a line; AceDL
applies it at once, so a write during the display changes the rest of that line.  The GX4000 has not been checked.
Writes made after the line's last displayed pixel and before the next line's first give the same result in both.

**6. Palette page writes land slightly early.**  A palette write shows from the pixel it lands on, as on the GX4000, but
about 0.6 characters earlier than in the hardware's photos.

## Where AceDL differs from the GX4000 (for comparison)

The sound DMA's REPEAT n makes one pass less than the GX4000; its soft scroll keeps only even values (a scroll of 15 moves
14 pixels); its DMA takes cycles from the Z80, which a GX4000's does not.  On the DMA interrupt's time (2) and the
starfield's timing (3) it has so far agreed with the GX4000.  When this emulator and AceDL disagree, neither should be trusted without a hardware check.
