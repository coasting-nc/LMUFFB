# Tuning guide: how to find a feel you like

> Updated December 2026 (FFB-HUB 0.8.401). Written mostly for Le Mans Ultimate (LMU). For RaceRoom, the same steps apply, but its built-in profiles are still being improved; see [RaceRoom](#raceroom).

> **Your safety:** a force feedback wheel can move suddenly and hurt you. Read [your safety](../../README.md#your-safety) first. This guide describes options and what they cost; what you try is your decision.

**Use this guide to find a feel you like:** which profile to try, and what to change first. To look up a single control, use the [guide to every effect](ffb_effects.md).

**Short version:** set the game up as below, try the built-in profiles first, adjust a few sliders in the Easy view, and only then fine-tune single effects with the help of the [troubleshooting questions and answers](ffb_troubleshooting_guide.md) and the [guide to every effect](ffb_effects.md). You do not need to build a profile from zero: that takes many hours and is rarely better than a built-in with a few changes.

## Step 1: set up the game and the wheel once

**LMU:**
- With the default **Shaft Torque** source, **LMU's own FFB settings do not change what you feel**, so keep whatever you use when you drive without the app. You do not need to turn LMU's force feedback off or set its Strength to 0 %; older guides and videos said so, but it is out of date.
- Optional: if your LMU version has **Use Constant Steering Force Effect**, turning it off may avoid a short bump when you leave or enter the car.
- **If you have a Logitech wheel** and feel no force from FFB-HUB, or a second force, turn off LMU's **Use vendor specific Force Feedback** and **TRUEFORCE**, then **restart LMU**.
- Enable **400 Hz telemetry** for a cleaner force (see the [README](../../README.md#installation--configuration)), and run the game in **Borderless** mode or VR.

The [troubleshooting guide](ffb_troubleshooting_guide.md#which-in-game-ffb-settings-should-i-use-in-lmu) explains what each LMU setting changes with FFB-HUB.

**RaceRoom:** keep your usual force feedback settings. With the app's **Steer Torque Source** on **Steering Rack** (recommended) they do not change what you feel. If two forces seem to fight, [turn RaceRoom's force feedback off](ffb_troubleshooting_guide.md#the-wheel-feels-like-two-forces-are-fighting).

### Your wheel's own software (Pit House, Fanatec, Simucube, Simagic, G HUB and others)

Everything the app sends passes through your wheel's own software before you feel it. Its settings change what the app's profiles feel like, so they are worth a few minutes. You do not have to change them; these are suggestions.

- **Choose where you set the strength; the choice is yours.** The wheel software's strength and the app's **Master Gain** multiply: with both low (for example 35 % and 47 %), the strength is cut twice. What to weigh:
  - **Wheel software high, app lower:** the wheel software's strength is often set high, at or near 100 %, to keep the wheel's full range and fine detail and to leave room before the hardest forces go flat. Then **Master Gain** is your everyday control. The cost: the strongest force the wheel can ever produce is then its full torque, which on a strong direct-drive wheel can be a sudden, very strong jolt in a crash, on a big kerb or if something goes wrong.
  - **Wheel software lower:** a lower strength (or a lower torque limit, where your wheel software has one) lowers the strongest force the wheel can produce, whatever the app or the game sends. Many owners of strong wheels choose this for safety. The cost: you may need a higher **Master Gain**, and on some wheels the finest vibrations get weaker.
  - Whatever you choose, start low, raise the strength step by step, and keep your hands and thumbs where a sudden kick cannot hurt them. Follow your wheel maker's safety advice first.
- **Keep the wheel software's own shaping light when you start.** Its smoothing, damping, friction and inertia settings, and any equalizer, act on everything the app sends: the more of them, the softer and slower the app's cues feel. The built-in profiles are made for wheel software that is close to neutral. For the most detail, try damping, friction and inertia at 0 or very low. The cost: the wheel can move faster and swing more easily, so lower the strength before you try, and [go in small steps](ffb_troubleshooting_guide.md#should-i-turn-off-my-wheelbase-softwares-effects). If you like some weight or damping from the wheel software, keep it, and expect to set the app's vibrations and kicks a little stronger.
- **Turn off doubled vibrations.** Many wheel programs add their own ABS, gear-shift or engine vibrations. If you turn on the same effect in the app, turn off the wheel software's version, so you feel one clear cue instead of two.
- **Keep the wheel's rotation** (steering angle) as you use it in the game.

**MOZA Pit House:**
- **Game Force Feedback Intensity** is the wheel software's strength, and Pit House's torque limit caps the strongest force (see the first point).
- **FFB Effect Equalizer:** lowering its higher sliders turns down the fine vibrations: road texture, slide rumble, kerbs and the app's other vibration cues. Start with it flat (all at 100 %) and use the app's own sliders for these cues. If your cockpit shakes or buzzes, keep the highest one or two sliders low: you lose only a little of the finest detail.
- **Natural Inertia**, **Natural Damping** and **Natural Friction** add weight and slow the wheel. Start low; high Natural Inertia dulls the first moment of a slide. A little of them is a matter of taste: with the strength lowered first, compare with 0 (or the lowest value) on the same corners and check whether you lose detail, and whether the wheel stays easy to control.
- Pit House's own **ABS** and **gear-shift vibrations**: keep only one source for each (see above).

**Fanatec, Simucube, Simagic, Logitech G HUB, Thrustmaster and others:** the same ideas apply. Look for the overall strength, any smoothing, damping, friction or inertia setting, and the program's own vibration effects.

If the app's cues feel faint or you have had to raise them a lot, check these settings first: see [the troubleshooting answer](ffb_troubleshooting_guide.md#the-cues-feel-faint-or-i-had-to-raise-many-effects-a-lot).

**In FFB-HUB:**
- Select your wheel under **FFB Device**.
- Set **Wheelbase Max Torque** to the maximum your wheel really gives, with the strength set in its own software. Never use it as a strength control.

## Step 2: try the built-in profiles

At least one built-in should already feel good. Drive a few laps with each candidate, on a car and track you know well, and keep the best one.

| If you want… | Try |
| --- | --- |
| A good all-round start (the default) | **e-Sports (smooth)** |
| The same, but lighter in corners, with stronger lock-up vibration and a firmer **Power Kick** | **e-Sports (smooth) v2 (Preview)** |
| The quickest, rawest feel, every road detail | **e-Sports** |
| Clear cues on a calm base | **Clear Cues All-Round** |
| Cornering information with nothing added on top | **Pure Cornering** |
| Every cue at a moderate level | **Balanced Feel** |
| Clear braking and lock-up feedback | **Clean Steering + Lock-Up** |
| Mostly the car's own steering | **Clean Steering**, **Minimalist Steering** or **Game Force Base** |
| Engine and gear shifts too | **Immersive** |
| A Thrustmaster T300 or similar belt or gear wheel | **T300 Default** |

The [README](../../README.md#choosing-a-profile-for-lmu) describes each built-in in more detail.

**Set the strength for your wheel with Master Gain.** The built-ins use the same share of your wheel's torque on every wheel:
- **Strong wheels (about 20–25 Nm):** lower Master Gain by about 30 % (for example 40 % → 28 %).
- **Weak wheels (about 5 Nm):** raise Master Gain to about 80–100 %, and raise **Minimum Vibration Strength** if vibrations feel faint.
- **One car feels different:** use **Car Steering Strength** for that car.

## Step 3: adjust a few sliders in the Easy view

The **Easy** view (top of the window) opens by itself with a built-in profile. A few sliders each set several related settings for you, keeping the profile's balance. A folded panel opens with a click on its name. Most drivers need only these:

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
7. **Refinement:** kerbs (**Kerb Softening**, **Steering Force Response**), grain (**Grain Smoothing**), and stability (**Shake Guard**) only if the wheel shakes by itself.

The [step-by-step tuning guide](step_by_step_tuning_guide.md) and [Dalking's video](https://www.youtube.com/watch?v=qAvCqoPBkys) walk through this approach in detail.

### How the slide cues work together

**Rotation Kick**, **SoP Self-Aligning Torque** and **Cornering Feel Boost (Slide)** tell you about a slide in sequence:
1. **Rotation Kick:** "the rear is starting to go", a short impulse that comes first.
2. **SoP Self-Aligning Torque:** "turn the wheel this way to catch it", a pull that follows quickly.
3. **Cornering Feel Boost (Slide):** "the car has a lot of momentum", weight that builds a little more slowly.

Too much boost makes the wheel feel like a brick and hides the pull; too much pull makes the wheel snap and can make it swing on fast corner exits.

## RaceRoom

RaceRoom support came after most of these guides were written, and its built-in profiles are still being improved. The same approach works: set up the game and the wheel once, try the built-ins, then adjust a few sliders.

**Set up once:** keep **Steer Torque Source** on **Steering Rack**, and see [your wheel's own software](#your-wheels-own-software-pit-house-fanatec-simucube-simagic-g-hub-and-others).

**Choose a built-in** (RaceRoom has its own; values do not carry over from LMU):

| If you want… | Try |
| --- | --- |
| The car's steering force with early warnings of the rear letting go, little else (the default) | **Pure Steering (DD Default)** |
| Every cue at a moderate level: cornering weight, understeer, braking weight, dips and gentle road feel | **Balanced Feel** |
| Clear weight in corners and a cue when the car starts to slide, without road vibrations; set up to follow the LMU profile e-Sports (smooth) | **e-Sports (smooth) (Preview)** |
| Clear braking weight, dips and restrained lock-up and ABS feedback | **Steering + Braking Feedback** |
| A calm wheel: softer peaks, gentle cues, quiet kerbs | **Calm** |
| Every effect on, newest versions first | **Latest Features (Preview)** |
| Only the car's own steering force, to add effects yourself | **Game Force Base** |
| A Thrustmaster T300 or similar belt or gear wheel | **T300 Default** |

**Then tune in this order, one change at a time, a few laps each, on a car and track you know:**
1. **Strength:** **Master Gain** until the heaviest corners feel strong but not flat at the wheel's limit. If peaks feel harsh, raise **Peak Force Softening** a little.
2. **Grain:** if the steering feels grainy, raise **Steering Smoothing** a little (the Easy view shows the delay it adds).
3. **Cornering and grip:** **Cornering Cues** in the Easy view, or on their own **Cornering Feel** (weight that builds with cornering) and **Understeer Effect** (lightening as the front loses grip).
4. **The rear:** **Rear Step-out Cue** and **Kick Strength** in the Easy view, or on their own **Slide Onset Kick** and the kicks.
5. **Dips and crests:** **Dip Compression Feel** adds a short thump at the bottom of dips such as Reid Park at Bathurst or Eau Rouge.
6. **Vibrations:** **Slide Rumble**, **Road Details** and **Spin Vibration**. If a vibration is on much of the time, lower it first.
7. **Save** the profile under a new name. RaceRoom has no per-car strength yet, so some cars (for example the Audi GT3) can feel heavier than others; a profile per class helps.

See the [RaceRoom answers](ffb_troubleshooting_guide.md#raceroom) in the troubleshooting guide and the [RaceRoom-only controls](ffb_effects.md#raceroom-only-controls).
