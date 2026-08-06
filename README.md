# Cardiac Excitation Simulator

An excitable-media simulation of the heart's electrical activity, running on an
anatomical conduction system, with three views side by side — the beating myocardium, the heart vector, and a
single labelled ECG beat you can step through frame by frame.

Open `index.html` in a browser. There is no build step and no dependencies.

It runs deliberately slower than real time (the speed slider starts at 0.3×) —
the point is to watch the wave move.

<p align="center"><img src="shots/trio.png" width="900" alt="myocardium, heart vector, and labelled single-beat ECG side by side, frozen mid-QRS"></p>

<p align="center"><img src="shots/beat.png" width="520" alt="one beat with P, Q, R, S, T and PR/QRS/ST intervals labelled on ECG graph paper"></p>

## What it is

Every tissue cell obeys the Aliev–Panfilov equations, a two-variable model of
cardiac excitable media:

```
∂u/∂t = ∇·(D∇u) − k·u(u−a)(u−1) − u·v
∂v/∂t = (ε₀ + μ₁v/(μ₂+u))·(−v − k·u(u−a−1))
```

`u` is normalized membrane voltage and `v` is the recovery variable that leaves
just-fired tissue refractory. It is solved explicitly on a 150 × 185 grid with
no-flux boundaries, iterating a precomputed list of ~5,400 tissue cells so empty
space costs nothing.

**Nothing about the heartbeat is scripted.** The SA node is stimulated on a
timer; everything downstream — the atrial sweep, the delay at the AV node, the
fast His–Purkinje run, apex-to-base ventricular activation, the shape of the ECG
— is a consequence of where the conduction tissue sits and how fast each region
diffuses charge.

## The anatomy

Chamber outlines are hand-authored in normalized coordinates, smoothed with
Catmull–Rom, and rasterized into a region mask. It is an anterior view, so the
right heart is on the viewer's left and the apex points down and to the right.

| Region | Role |
|---|---|
| SA node | pacemaker, fires at the set rate |
| Atrial myocardium | normal `D`, short action potential |
| Bachmann's bundle | fast interatrial tract — without it the left atrium is an electrical island |
| Fibrous annulus | insulating; the atria and ventricles are electrically separate |
| AV node | a narrow slow strand, the only path through the annulus — this is the PR interval |
| His bundle, bundle branches, Purkinje | ~2.5× the conduction velocity of muscle |
| Ventricular myocardium | normal `D`, long action potential |

The mask is verified by flood fill: every tissue cell is reachable from the SA
node, and with the AV node removed, exactly zero ventricular cells are.

## The three views

They sit side by side and always show the *same instant*, so an impulse can be
followed from tissue → vector → trace and back.

1. **Myocardium** — the wave of depolarization crossing the heart, with the
   conduction system, blood-filled chambers (right heart blue, left heart red),
   and the great vessels. The gold arrow is the net heart vector; the dashed line
   is the selected lead's axis through the heart.
2. **Heart vector** — the vectorcardiogram, the path the vector tip traces over
   one beat, on the hexaxial reference. Live magnitude, angle, and the projection
   onto the current lead are read out beneath it.
3. **One beat** — a single cardiac cycle on ECG graph paper, with **P, Q, R, S,
   T** and the **P–R, QRS, S–T** intervals labelled, exactly as in a textbook.

**Step through a beat.** Drag the scrubber (or the ◀ ▶ buttons) under the ECG and
the whole thing freezes: the trace grows a cursor, and the myocardium and the
vector **rewind with it**, frame by frame. Park the cursor on the R wave and the
ventricles are lit and the arrow points at the apex; slide back to the P wave and
only the atria are active. This is the tool for attributing each bump on the
trace to what the heart is doing.

The scrolling three-lead strip at the bottom keeps running underneath, for the
rhythm-level view.

## Where the ECG comes from

Every wavefront is a little current dipole pointing the way it travels. Sum them
over the tissue and you get **one vector**, and the deflection in any lead is
just that vector projected onto the lead's axis — which is why one heart produces
three different-looking limb leads at once.

**Propagation vectors** (blue) point along `−∇u` — the direction each patch of
wavefront is travelling. They appear only on live fronts, and during reentry
they visibly circulate around the phase singularity.

**The net dipole** (gold arrow) is the sum of all of them: the heart vector. The
green bar beside it is that vector's component along the selected lead axis —
which *is* the height of the trace at that instant. Watch the arrow swing during
the QRS and the green bar grow and shrink with the R wave.

**Three limb leads** are drawn from the one vector: I at 0°, II at 60°, III at
120°. Nothing else differs between them. Because they are projections of a
single vector, Einthoven's law (II = I + III) holds exactly — verified to
0.0000 — and the mean QRS axis of ~60° is why lead II is the tallest.

The propagation vectors, the net dipole and its lead projection, the three limb
leads, and the vector loop are all different windows onto that one fact.

## Things to try

- **Third-degree AV block** — P waves march on independently while a His escape
  pacemaker drives the ventricles at ~38 bpm.
- **Induce reentry** — seeds a rotor. Watch the vectors circle its core.
- **Defibrillate** — depolarizing everything at once leaves the rotor nowhere to
  propagate; sinus takes back over.
- Click anywhere on the myocardium to stimulate it directly, and try landing an
  ectopic beat on the tail of the preceding one.
- **Switch the lead axis** between I, II and III and watch the *same beat*
  change shape. The vector never changes — only the axis you measure it along.
- Watch the gold arrow during the QRS: it sweeps from the septum toward the
  apex and left, which is exactly why the QRS is upright in II and III.

## Why the beat has the shape it does

Getting a tracing that a clinician would accept took four corrections, each
traceable to something physical rather than to curve-fitting:

- **A flat PR segment** needs the atria to finish well before the ventricles
  start. Speeding atrial conduction brings the P wave down to ~90 ms, leaving a
  genuine isoelectric gap before the QRS.
- **A narrow QRS** needs the ventricles to fire nearly at once, which is what
  the subendocardial Purkinje network is for. Extending it over the whole
  endocardium brought the QRS from 123 ms to ~95 ms.
- **No His deflection.** The conduction system is under 1% of the muscle mass,
  so it contributes nothing measurable at the body surface — which is why a His
  recording needs an intracardiac catheter. Excluding it removed a spurious
  bump between P and QRS.
- **A flat ST segment.** Atrial repolarization was landing in the ST segment and
  dragging it down. Real atrial action potentials are much shorter than
  ventricular ones; shortening them hides atrial repolarization inside the QRS,
  where it belongs, and the ST returns to baseline.

## Two modelling decisions worth knowing about

**The T wave is upright because the repolarization gradient is imposed.** With a
uniform action potential, the tissue that depolarizes last also repolarizes last,
which forces a T wave pointing opposite the QRS. Real ventricles repolarize in
roughly the reverse of their activation order, and that reversal is what makes
the T concordant. The model reproduces it by shortening APD in proportion to
activation time — measured, not assumed: on startup it runs one beat, records
when each cell activates, and re-tunes from that map. A transmural (endo→epi)
gradient is layered on top.

**Reentry needs a substrate, so the button creates one.** With a healthy action
potential the wavelength (conduction velocity × refractory period) is longer than
the ventricle itself, so a rotor runs out of excitable tissue and dies — which is
exactly why a normal heart resists fibrillation. "Induce reentry" first shortens
the refractory period, the way ischaemia does, and then seeds the rotor:
substrate, then trigger. Defibrillating clears both.

## Calibration

The published Aliev–Panfilov scaling (1 time unit = 12.9 ms at `D` = 1) assumes a
cell about 6 mm across. This grid resolves the heart at ~0.75 mm, so the time
scale and recovery rate are re-fitted by measuring the model directly rather than
carrying over constants that do not apply. `P.msPerTU` is set from measured
conduction velocity (target 0.5 mm/ms) and `P.recov` from measured APD.

Resulting intervals, measured from the simulation:

| | 45 bpm | 60 bpm | 72 bpm | 110 bpm | 160 bpm | normal |
|---|---|---|---|---|---|---|
| PR | 162 | 164 | 166 | 174 | 82 | 120–200 ms |
| QRS | 94 | 95 | 96 | 101 | 108 | ≤ 120 ms |
| QT | 457 | 417 | 389 | 328 | 292 | 350–430 @ 60 |
| QRS axis | 60 | 61 | 61 | 60 | 56 | −30 to +90° |

The measured rate matches the SA setting exactly from 45 to 160 bpm. PR
*lengthens* slightly as the rate climbs, which is real behaviour — the AV node
recovers more slowly than the tissue around it, and pushing the rate high enough
makes it drop beats. In complete heart block, PR is reported as nothing at all
rather than as a number, because the atria and ventricles are no longer related.

Lead amplitudes at 60 bpm: I = 2.02, II = 3.58, III = 1.85, with the T wave
about 0.3 of the R. `II − (I + III)` is zero to four decimals.

PR, QRS and QT are read from the tissue rather than from the waveform — those
intervals are *defined* by activation and recovery timing, and measuring them
directly is both exact and immune to the morphology ambiguities that make
waveform callipers unreliable in odd rhythms.

## Verifying it yourself

The page exposes `window.__sim` for headless checks — `heart`, the parameter
block `P`, and `run(ms)` to advance the simulation without waiting on real time:

```js
const { heart, run } = window.__sim;
heart.reset(); heart.bpm = 60;
run(10000);
console.log(heart.rate(), heart.iv, heart.axis);
// → 60 { pr: 164, qrs: 95, qt: 417 } 61

// leads are projections of the same vector, so this is exactly zero
const i = heart.hx.length - 1;
console.log(heart.lead(i, 60) - (heart.lead(i, 0) + heart.lead(i, 120)));
```

Changing anything in `P` or `REGION` takes effect after `heart.retune()`.
