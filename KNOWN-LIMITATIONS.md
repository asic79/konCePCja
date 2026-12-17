# This fork, and what it still gets wrong

This is [ikari-pl/konCePCja](https://github.com/ikari-pl/konCePCja) with the Amstrad Plus / GX4000 fixes that are waiting for
review upstream, one commit each.  It is **temporary**: as upstream merges each pull request, its commit is dropped here,
and once all are in, this fork goes back to plain upstream.  Report emulator bugs upstream; this file lists only what is
known about the Plus fixes and their limits.

Everything below was measured on a real GX4000 (test cartridges photographed or filmed on a CRT/OSSC), and where useful
compared with AceDL.

## The commits on top of upstream

| Commit | Upstream |
|---|---|
| The raster interrupt fires at the programmed line's HSYNC | PR #218 |
| The AY's measured volume curve, band-limited resampling | #220, PR #221 |
| Sprites keep their Y when the display begins above the canvas | #223, PR #224 |
| A split must be set before the display of its line ends | PR #225 |
| The sound DMA's LOOP goes back to the instruction after REPEAT | PR #227 |
| Sprites that begin left of or above the display are shown | #228, PR #229 |
| Sprite bytes 5 to 7 write its magnification too | #230, PR #231 |
| An interrupt after EX (SP),HL or INC rr is served 1 us sooner | #232, PR #233 |
| The sound DMA's REPEAT n runs the loop n times | #234, PR #235 |
| The Plus registers read back what a GX4000 gives | #236, PR #237 |
| A split on the frame's last line starts the next frame | #238, PR #239 |
| A halted Z80 grants the bus to the DMA | #242, PR #243 |
| The vertical soft scroll counts its own rows | #244, PR #245 |
| Test options: DMA without CPU time, vector bug models, VSYNC log | not for upstream as they are |

## Settings closest to a GX4000

    KONCPC_TIER=faithful                       (or tier set faithful over IPC)
    -O asic.dma_cpu_free=1

- **`faithful` tier.**  The fast tier draws some Plus lines wrongly (below).
- **`asic.dma_cpu_free=1`.**  On a GX4000 the sound DMA takes no measurable CPU time; by default the emulator takes 1 us a
  line from the CPU while a channel runs, so code that counts its own time drifts.

## Known limitations

**1. The sound DMA and the CPU (worked around by an option).**  A GX4000's DMA does not slow the CPU: a timed loop drew
a straight stripe on every line while the DMA played.  The emulator holds the CPU by default; `asic.dma_cpu_free=1` reads
the DMA lists straight from RAM with no bus request, and draws the stripe as the GX4000 does (within ~2 us).  With that
option the CPU and the DMA can both reach the AY in the same moment; a CPU read of the AY (the joypad) that falls between
the DMA's register select and its write would read the DMA's register.  The option makes the DMA's AY write wait while
the CPU has an I/O cycle on the PPI.  How the real ASIC keeps the two apart is not known: this is a model, not a
measurement.

**2. When a DMA channel's interrupt arrives.**  On a GX4000 a channel's INT comes later in the line than here: about 2 us
later with one channel's instruction on the line, and about 9 us later again when another channel runs a LOAD first.  So
its time in the line moves with what the DMA plays.  The emulator gives a fixed, earlier time.  Code that waits for a DMA
interrupt with a short margin can work here and fail on the hardware.  (AceDL's interrupts come late, as the GX4000's.)

**3. Programs run a little faster than on a GX4000, cause not found.**  A starfield that keeps up here falls behind on
the GX4000 from its first frames (and in AceDL), even with `asic.dma_cpu_free=1`.  Until this is found, treat a frame
budget that only just fits here as not fitting.

**4. The fast tier draws part of a line one character late.**  On some Plus lines, from somewhere after the first
character to the line's end, the picture is 8 pixels to the right, though screen memory and the registers are right.
Seen on lines whose character row crosses the CRTC address wrap.  The `faithful` tier is right; the batched and per-tick
paths disagree about the Plus's one-character display delay.

**5. The vectored interrupt bug is not modelled.**  A GX4000 sometimes gives vector +4 instead of +6 for the raster
interrupt in IM 2: a program with only the +6 slot set crashed within seconds on the hardware; with +4 set as well it
ran.  The emulator always gives +6.  `asic.raster_vector_bug=N` (and `asic.vector_bug_rate`) are rough models for
testing; when and how often the real ASIC does it is not known.  Fill every vector slot your interrupts can use.

**6. When the soft scroll is taken for a line.**  The emulator takes the horizontal soft scroll once a line; AceDL
applies it at once, so a write during the display changes the rest of that line.  The GX4000 has not been checked.
Writes made after the line's last displayed pixel and before the next line's first give the same result in both.

**7. Palette page writes land slightly early.**  A palette write shows from the pixel it lands on, as on the GX4000, but
about 0.6 characters earlier than in the hardware's photos.

## Where AceDL differs from the GX4000 (for comparison)

The sound DMA's REPEAT n makes one pass less than the GX4000; its soft scroll keeps only even values (a scroll of 15 moves
14 pixels).  On DMA CPU time (1), the DMA interrupt's time (2) and the starfield's timing (3) it has so far agreed with
the GX4000.  When this emulator and AceDL disagree, neither should be trusted without a hardware check.
