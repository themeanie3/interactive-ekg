# Cardiac Excitation Simulator

An excitable-media simulation of the heart's electrical activity, running on an
anatomical conduction system, with propagation vectors and an ECG derived from
the same field you are watching.

Open `index.html` in a browser. There is no build step and no dependencies.

<p align="center"><img src="shots/03-qrs.png" width="520" alt="mid-QRS: the wavefront sweeping from the septum toward the apex"></p>

<p align="center"><img src="shots/ecg-sinus.png" width="760" alt="derived lead II: P wave, QRS and T wave on ECG graph paper"></p>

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

## The overlays

**Propagation vectors** point along `−∇u`, the direction the wavefront is
actually travelling, and are drawn only where a cell sits in a live front. During
reentry they visibly circulate around the phase singularity.

**The ECG** is a genuine pseudo-electrogram integrated over the whole field,
`φ = Σ (∇u·r̂)/r²`, at a virtual electrode placed down and to the left for a
roughly lead-II axis. The P wave, PR interval, QRS, and T wave are consequences
of the physics, and they fall apart on their own during fibrillation.

## Things to try

- **Third-degree AV block** — P waves march on independently while a His escape
  pacemaker drives the ventricles at ~38 bpm.
- **Induce reentry** — seeds a rotor. Watch the vectors circle its core.
- **Defibrillate** — depolarizing everything at once leaves the rotor nowhere to
  propagate; sinus takes back over.
- Click anywhere on the myocardium to stimulate it directly, and try landing an
  ectopic beat on the tail of the preceding one.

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
| PR | 139 | 140 | 142 | 146 | 108 | 120–200 ms |
| QRS | 113 | 114 | 114 | 118 | 123 | ≤ 120 ms |
| QT | 375 | 347 | 329 | 289 | 266 | 350–430 @ 60 |

The measured rate matches the SA setting exactly at every rate. PR shortens at
160 bpm because the P wave starts landing on the preceding T — which is what
happens in a real tachycardia too.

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
console.log(heart.rate(), heart.iv);   // → 60 { pr: 140, qrs: 114, qt: 347 }
```

Changing anything in `P` or `REGION` takes effect after `heart.retune()`.
