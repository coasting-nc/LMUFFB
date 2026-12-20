# FFB-HUB tuning recommendations: how to find a feel you like

> Updated December 2026 (FFB-HUB 0.8.302). Written mostly for Le Mans Ultimate (LMU). For RaceRoom, the same steps apply, but its built-in profiles are still being improved; see [RaceRoom](#raceroom).

**Short version:** set the game up as below, try the built-in profiles first, adjust a few sliders in the Easy view, and only then fine-tune single effects with the help of the [troubleshooting questions and answers](ffb_troubleshooting_guide.md) and the [guide to every effect](ffb_effects.md). You do not need to build a profile from zero: that takes many hours and is rarely better than a built-in with a few changes.

## Step 1: set up the game and the wheel once

**LMU:**
- With the default **Shaft Torque** source, **LMU's own FFB settings do not change what you feel**, so keep whatever you use when you drive without the app. You do not need to turn LMU's force feedback off or set its Strength to 0 %; older guides and videos said so, but it is out of date.
- Optional: turning off **Use Constant Steering Force Effect** may avoid a short bump when you leave or enter the car. On Logitech wheels, turn off LMU's **TRUEFORCE** if you feel a second force.
- Enable **400 Hz telemetry** for a cleaner force (see the [README](../../README.md#installation--configuration)), and run the game in **Borderless** mode or VR.

The [troubleshooting guide](ffb_troubleshooting_guide.md#which-in-game-ffb-settings-should-i-use-in-lmu) explains what each LMU setting changes with FFB-HUB.

**RaceRoom:** turn off RaceRoom's force feedback (or set its FFB Strength to 0 %) and keep the app's **Steer Torque Source** on **Steering Rack**.

**In FFB-HUB:**
- Select your wheel under **FFB Device**.
- Set **Wheelbase Max Torque** to your wheel's real rating, once. Never use it as a strength control.
- In your wheelbase software, turn off or set low its own extras (detail boost, damper, friction, inertia, smoothing).

## Step 2: try the built-in profiles

At least one built-in should already feel good. Drive a few laps with each candidate, on a car and track you know well, and keep the best one.

| If you want… | Try |
| --- | --- |
| A good all-round start (the default) | **e-Sports (smooth)** |
| The quickest, rawest feel, every road detail | **e-Sports** |
| Clear cues on a calm base | **Clear Cues All-Round** |
| Cornering information with nothing added on top | **Pure Cornering** |
| Every cue at a moderate level | **Balanced Feel** |
| Clear braking and lock-up feedback | **Clean Steering + Lock-Up** |
| Mostly the car's own steering | **Clean Steering**, **Minimalist Steering** or **Game Force Base** |
| Engine and gear shifts too | **Immersive** |
| A Thrustmaster T300 or similar belt or gear wheel | **T300 Default** |

The [README](../../README.md#choosing-a-profile-for-lmu-ffb-hub-0840-and-later) describes each built-in in more detail.

**Set the strength for your wheel with Master Gain.** The built-ins use the same share of your wheel's torque on every wheel:
- **Strong wheels (about 20–25 Nm):** lower Master Gain by about 30 % (for example 40 % → 28 %).
- **Weak wheels (about 5 Nm):** raise Master Gain to about 80–100 %, and raise **Minimum Vibration Strength** if vibrations feel faint.
- **One car feels different:** use **Car Steering Strength** for that car.

## Step 3: adjust a few sliders in the Easy view

The **Easy** view (top of the window) opens by itself with a built-in profile. A few sliders each set several related settings for you, keeping the profile's balance. Most drivers need only these:

1. **Master Gain:** overall strength.
2. **Steering Smoothness:** move right if the road feels grainy or kerbs harsh; left for every detail.
3. **Cornering Cues:** more or less weight in corners.
4. **Rear Step-out Cue** and **Kick Strength:** how early and how strongly the wheel tells you the rear is stepping out. Lower them if the wheel shakes by itself on fast straights.
5. **Brake Feel** and **Lockup Strength:** weight and vibration under braking.

Change one slider at a time and drive the same corners each time. To keep your changes, save the profile under a new name (built-ins stay as they are).

## Step 4: fine-tune remaining issues with the two guides

If one thing still feels wrong, or you want a specific improvement:

- Look up what you feel in the [troubleshooting questions and answers](ffb_troubleshooting_guide.md). Each answer says which control to try first and what next.
- Look up any control in the [guide to every effect](ffb_effects.md): what it does, which way to move it, and what to watch out for.
- **Tip:** paste the links to these two pages into an AI chat assistant, describe what you feel (wheel, car, track, profile), and ask it which settings to change, answering from these two pages only.

Good habits:
- **Save a copy first** (Duplicate), so you can always go back.
- **Change one control at a time**, in small steps, and put it back if it does not help.
- **Avoid pushing one effect very high:** it tends to hide the others.
- **Watch the Force Meter** (General tab): if the force often reaches your wheel's limit, lower Master Gain before raising any effect.

## Optional: building a profile layer by layer

If you enjoy tuning and want to understand each effect on its own, you can build a profile in layers, testing each layer alone. **This takes a long time and is not needed for a good feel.** Start from **Game Force Base** (only the game's force) or from a built-in, and work in this order:

1. **Strength:** Master Gain, so the strongest corners never hit a flat "wall".
2. **The front:** Steering Shaft Gain for the weight on straights and gentle turns; **Understeer Effect** if you want the steering to go light at the front limit.
3. **Corner weight:** **Cornering Weight**, **Cornering Feel** and **Direction Change Weight**. Small amounts are usually enough; too much makes the wheel shake by itself on fast straights.
4. **The rear:** **SoP Self-Aligning Torque** for the pull toward counter-steer, then **Rotation Kick**, **Braking Kick** and **Power Kick** for the early warnings. Keep the kicks short and sharp.
5. **Braking:** **Brake Feel**, then **Lockup Vibration**.
6. **Textures:** **Road Details**, **Slide Rumble**, **Spin Vibration**, and engine and gear shifts if you like them.
7. **Refinement:** kerbs (**Kerb Softening**, **Steering Force Response**), grain (**Grain Smoothing**), and stability (**Shake Guard** or **Smart Hands-off Protection**) only if the wheel shakes by itself.

The [step-by-step tuning guide](step_by_step_tuning_guide.md) and [Dalking's video](https://www.youtube.com/watch?v=qAvCqoPBkys) walk through this approach in detail.

### How the slide cues work together

**Rotation Kick**, **SoP Self-Aligning Torque** and **Cornering Feel Boost (Slide)** tell you about a slide in sequence:
1. **Rotation Kick:** "the rear is starting to go", a short impulse that comes first.
2. **SoP Self-Aligning Torque:** "turn the wheel this way to catch it", a pull that follows quickly.
3. **Cornering Feel Boost (Slide):** "the car has a lot of momentum", weight that builds a little more slowly.

Too much boost makes the wheel feel like a brick and hides the pull; too much pull makes the wheel snap and can make it swing on fast corner exits.

## RaceRoom

RaceRoom support came after most of these guides were written, and its built-in profiles are still being improved. Start from **Pure Steering (DD Default)** (the default) or one of the other RaceRoom built-ins, use the Easy view's **Steering Smoothing**, **Cornering Cues**, **Rear Step-out Cue** and **Kick Strength**, and use Master Gain for strength. RaceRoom has no per-car strength yet, so some cars (for example the Audi GT3) can feel heavier than others; a profile per class helps. See the [RaceRoom answers](ffb_troubleshooting_guide.md#raceroom) in the troubleshooting guide.
