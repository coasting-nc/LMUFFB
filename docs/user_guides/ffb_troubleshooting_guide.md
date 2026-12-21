# FFB-HUB troubleshooting: questions and answers

> Updated December 2026 (FFB-HUB 0.8.302). Written mostly for Le Mans Ultimate (LMU); RaceRoom answers are marked, and [RaceRoom](#raceroom) collects the differences. RaceRoom's built-in profiles are still being improved.

Find your question below and try the answer. Each answer says what to change first and what to try next. To see what a control does in detail, look it up in the [guide to every effect](ffb_effects.md). For the order in which to tune, see the [tuning recommendations](FFB%20Tuning%20Recommendations.md).

**Tip:** you can paste the link to this page and the link to the [guide to every effect](ffb_effects.md) into an AI chat assistant. Then describe what you feel, your wheel, the car and your profile, and ask it what to change. Ask it to answer from these two pages only.

## Before you change anything

1. **Save a copy of your profile** (Duplicate), so you can always go back.
2. **Change one control at a time**, test on the same car, track and corner, and put it back if it does not help.
3. **Start from a built-in profile.** Most problems are easier to fix from a built-in than from a profile with many changes. **e-Sports (smooth)** is the default.
4. **Lower your wheel's strength** before trying anything that could make forces stronger, especially on a direct-drive wheel.

## Quick finder

| Topic | Questions |
| --- | --- |
| [Setting up](#setting-up) | In-game settings, no force at all, settings folder, Smart App Control, two forces fighting |
| [Strength](#strength) | Too heavy, too light, strong or weak wheel, one car feels different |
| [Kerbs, road and grain](#kerbs-road-and-grain) | Harsh kerbs, grainy road, rattle, pulsing in corners |
| [Oscillation and shaking](#oscillation-and-shaking) | Wheel shakes on straights or corner exits, high-speed shake |
| [Braking](#braking) | Too much vibration under braking, ABS shake, heavy at turn-in |
| [Grip and slides](#grip-and-slides) | No understeer warning, rear slide felt too late, rear steps out without warning, wheel pushes back hard in a spin, numb turn-in |
| [Vibrations and immersion](#vibrations-and-immersion) | Too much or too little vibration, engine and gear-shift feel |
| [Messages from the app](#messages-from-the-app) | "LMU steering signal is not changing", "Windows offers no force feedback", 100 Hz notice |
| [The app window](#the-app-window) | Too many options, overlays flicker, window too small or too large |
| [Profiles, updates and logs](#profiles-updates-and-logs) | Sharing profiles, updating, recording a log |
| [RaceRoom](#raceroom) | RaceRoom setup and differences |

## Setting up

### Which in-game FFB settings should I use in LMU?

**Short answer: whatever you like.** With the default **Shaft Torque** source (Front Axle tab, Steer Torque Source), LMU's own FFB settings do not change what you feel through FFB-HUB, so you can keep the settings you use when you drive without the app. You do not need to change them each time you switch between FFB-HUB and LMU's own force feedback. You also do not need to turn LMU's force feedback off or set its Strength to 0 %; older guides and videos said so, but that advice is out of date.

| LMU setting | Do you need to change it? | What it changes with FFB-HUB |
| --- | --- | --- |
| **Strength, Steering Torque Sensitivity, Minimum Steering Torque, Smoothing** | **No**, with Shaft Torque | Nothing you feel. One small extra: when you drive a car FFB-HUB does not know yet, it learns that car's strength while LMU's Sensitivity is 100 % and Minimum Steering Torque is 0 % (any Strength above 0 % works). With other values it uses a typical strength for the car's class, and you can set **Car Steering Strength** yourself if that car feels too heavy or too light. |
| The same settings, with the **In-Game FFB** source | **Your choice** | With In-Game FFB, LMU's settings shape the force you feel, as they do without the app. For LMU's plain force, use Strength 100 %, Sensitivity 100 %, Minimum Steering Torque 0 % and Smoothing 0, and set the strength in FFB-HUB. |
| **Use Constant Steering Force Effect** | **No.** Turning it off is optional | While you drive, FFB-HUB controls the wheel. LMU can take it back for a moment when you leave or enter the car, or when a menu takes focus, and FFB-HUB takes it back within a few thousandths of a second. Turning this off may avoid a short bump at those moments; we have not seen a difference you can feel. |
| **TRUEFORCE** (Logitech wheels) | **Optional:** turn it off if the wheel feels odd | It can add LMU's own vibrations next to FFB-HUB's forces. Try turning it off if you feel a second force, for example after a pit visit. |
| **400 Hz telemetry** (Plugin Mask = 1 in LMU's Settings.JSON) | **Optional, recommended** | A cleaner, quicker force. The [README](../../README.md#installation--configuration) has the steps, and the app shows a notice while LMU runs at 100 Hz. 100 Hz works fine too. |
| **Borderless display mode** (or VR) | **Recommended** | It avoids the game minimising, and lets FFB-HUB's on-screen messages show over the game. It does not change the force. |

If you feel two forces fighting, or the wheel feels odd after a pit visit, see [the wheel feels like two forces are fighting](#the-wheel-feels-like-two-forces-are-fighting).
### The wheel has no force at all

1. Check that **FFB Device** (General tab, Game and Wheel) is your real wheel, not a pedal set or button box.
2. Check that the status line says **Connected to LMU** (or RaceRoom), and that the game is on track, not in a menu.
3. Check **Master Gain** and your wheel software's own strength: neither should be very low.
4. If the app says **"Windows offers no force feedback for this wheel"**, see [that question](#windows-offers-no-force-feedback-for-this-wheel).
5. Close other programs that may take over the wheel.

### The app says it cannot set up or save its settings folder

The FFB-HUB folder is somewhere Windows does not let it write, for example inside `C:\Program Files`, or in a folder that a cloud service keeps in sync. **Move the whole FFB-HUB folder to a normal folder**, such as Documents or Downloads, and start it again.

### Windows (Smart App Control) blocks the app from starting

Smart App Control only lets apps run that carry a signature it trusts, and it has no list of exceptions. We are working on this. Until then, the only way to run the app on that PC is to turn Smart App Control off (Windows Security > App & browser control > Smart App Control settings). On older Windows 11 versions it cannot be turned back on without resetting Windows; recent versions allow it. Decide for yourself whether you want that.

### The wheel feels like two forces are fighting

Something else is probably sending forces to the wheel too. Try these in order:
1. In LMU, turn off **Use Constant Steering Force Effect** and, on Logitech wheels, **TRUEFORCE**.
2. In RaceRoom, turn off RaceRoom's force feedback, or set its FFB Strength to 0 %.
3. Close any other program that sends forces to the wheel.
4. If it started after a pit visit, go to the menu and back on track.
5. If it still happens, set LMU's FFB Strength to 0 % as a test, with the Shaft Torque source. If that cures it, tell us with a log, because it helps us find the cause.

### The force goes the wrong way (the wheel pushes away from centre)

Tick **Invert FFB Signal** (General tab, or the Easy view) while parked, and check at low speed before driving. Invert either in the app or in the game, never both.

### Should I turn off my wheelbase software's effects?

**Yes, mostly.** Turn off or set low your wheelbase software's own extras: detail or texture boost, damper, friction, inertia, and its smoothing. FFB-HUB already shapes the force, and the wheel feels cleaner when the base adds nothing of its own. If the wheel feels grainy with everything off, add a little damper in the wheel's software.

## Strength

### Everything is too heavy, or too light

Use **Master Gain**. It scales everything together: steering, the added cues and the vibrations. Keep **Wheelbase Max Torque** at your wheel's real rating; do not use it as a strength control, because it also moves the safety limits and every effect set as a share of your wheel.

### I have a strong wheel (about 20–25 Nm) and the built-ins feel heavy

Lower **Master Gain** by about 30 %: from 40 % to about 28 % in e-Sports (smooth), Clear Cues All-Round, e-Sports and Immersive; from 44 % to about 31 % in Balanced Feel and Pure Cornering. Drivers on strong wheels settled at about 5 Nm at the heaviest steering. Keep Wheelbase Max Torque at the real rating.

### I have a weak wheel (about 5 Nm, or a belt or gear wheel) and the built-ins feel light

Raise **Master Gain** to about 80–100 %. Higher values add weight in normal corners, but the hardest corners then go flat at the wheel's limit. If road, lock-up or other vibrations feel too faint, raise **Minimum Vibration Strength** (General tab, Wheelbase Configuration). On a Thrustmaster T300 or similar belt or gear wheel, also try the **T300 Default** profile; on a weaker direct-drive wheel keep the other built-ins.

### One car feels heavier or lighter than the others

Each car starts at a similar strength automatically. If one car still feels different, change **Car Steering Strength** for that car (Front Axle tab or the Easy view, also while driving, or with a wheel button). A higher value makes the steering lighter. The app remembers it for that car on your computer, for every profile.

### Details disappear in fast corners; the wheel hits a flat "wall"

The force is reaching its limit. Lower **Master Gain** a little, or lower the strongest added effect (often **Cornering Feel** or **Cornering Weight**, or **Cornering Cues** in the Easy view). The **Force Meter** (General tab; View > Force Meter keeps it on screen) shows how often the limit is reached.

### The steering is strong but the added effects are faint (or the other way round)

Change the balance with **Steering Shaft Gain** (or **In-Game FFB Gain** with the In-Game FFB source): lower it for more effects compared with the steering, raise it for more steering. **Game Force Only** (Front Axle, or the Easy view) lets you feel the game's force alone, to compare.

### The steering got weaker after a visit to the pits, or after the race finished

Some drivers have reported weaker steering after pit stops or after the finish line. If it happens to you, record a log (see [recording a log](#how-do-i-record-a-log-to-report-a-problem)) and report it. Leaving to the menu and going back on track usually restores the force.

### I set Wheelbase Max Torque higher to get more headroom, and the effects became weak

Put **Wheelbase Max Torque** back to your wheel's real rating. Many effects are set as a share of your wheel, so a wrong value (for example 100 Nm on a 12 Nm wheel) makes them many times weaker. For headroom, lower **Master Gain** or raise **Strength Margin** instead.

## Kerbs, road and grain

### Kerbs feel too harsh (sharp jolts)

1. Try **Kerb Softening (Preview)** (Front Axle tab, below Steering Smoothing). It softens the sharp jolts on kerbs, verges and grass and leaves the road as it was. Start at 100 %.
2. Or set **Steering Force Response** (Front Axle) to **Responsive** instead of Direct: softer kerbs with almost no delay.
3. For the softest kerbs, choose **Smooth**: the whole steering force then comes about 5 ms later at LMU 400 Hz (7.5 ms at 100 Hz). The delay is shown below the setting.
4. In the Easy view, move **Steering Smoothness** to the right.

**Kerb Calming** only calms the rear counter-steering cue on kerbs; it does not soften the kerb jolts themselves. Some cars, for example the BMW M4 and the Corvette LMGT3, have stronger kerb jolts of their own in LMU than other GT3 cars.

### The road feels grainy, especially with LMU at 400 Hz

At 400 Hz the game sends finer detail. Try, in this order:
1. **Steering Force Response** and **Force Response** on **Responsive** instead of Direct.
2. **Grain Smoothing (Preview)** (Front Axle): calms the fine grain on normal road and keeps kerbs, grass and gravel at full strength. It adds a little delay, shown under the slider.
3. **Steering Smoothness** to the right in the Easy view.

Going back to LMU's 100 Hz is also fine; the 400 Hz notice is only advice.

### The wheel rattles or clicks, like a coin in a washing machine

Set **Force Response** (Advanced tab) to **Responsive**, add a little **Kerb Softening (Preview)** and **Grain Smoothing (Preview)**. One AccuForce driver said this made the rattle "very, very faint". The built-in profiles already use these settings.

### I feel a rhythmic pulsing when coasting through corners

In LMU, a pulsing that follows the speed of the front wheels comes from the car's own steering force in the game, not from an FFB-HUB effect; it is there even with **Game Force Only**. If it bothers you, lower the bands around 25–30 Hz in your wheelbase software's equalizer, if it has one. The grip, understeer and slide cues sit well below those bands, so you lose none of them.

### Kerbs feel numb, or the wheel feels numb over bumps

Lower **Kerb Softening** and **Kerb Calming** if you raised them, and set **Steering Force Response** to **Direct** for the most detail. Some cars feel numb over kerbs in LMU's own force too; **Road Details** (Vibrations tab) adds a road and kerb texture on top.

## Oscillation and shaking

### The wheel shakes by itself on fast straights, or jerks when leaving fast corners

1. Keep your hands on the wheel at speed: most wheels oscillate when released.
2. Lower **Rotation Kick** (for example to 10–15 %) and **SoP Self-Aligning Torque**. In the Easy view, lower **Rear Step-out Cue** and **Kick Strength**.
3. Lower **Cornering Feel** if it is high.
4. Lower **Direction Change Weight** if the first degrees of turn-in also feel heavy.
5. Try **Shake Guard** (General tab) or a little **Smart Hands-off Protection**: both calm the wheel only when it starts swinging by itself.

### The wheel shakes in a straight line at very high speed (for example in a Hypercar)

Raise **Activation Threshold** under Rotation Kick (Cornering and Rear Axle tab), or lower **Rotation Kick**. With a threshold of 0 the kick reacts to the smallest movements at high speed.

### The wheel wobbles on banking or fast corners after I changed the Braking Kick

Put **Braking Kick Threshold** and **Unload Sens.** back to 1.0, as in the built-in profiles. A low threshold together with a high Unload Sens. makes the kick switch on and off. Raise **Braking Kick Gain** gently instead.

### Violent shaking or oscillation in general

Lower **Master Gain** a little and check that **Wheelbase Max Torque** matches your wheel. Then lower the kicks and **SoP Self-Aligning Torque**. If it still happens on a built-in profile, record a log and report it.

### The wheel shakes when stopped or at very low speed

Raise **Stationary Damping** (General tab).

## Braking

### Too much vibration while braking

- Lower **Lockup Strength** (Braking tab, or the Easy view), for example to 20 %. On **Lock-up Slip**, move the left marker right so it starts later, and the right marker right so it reaches full strength later.
- A shake when ABS works comes from the game's own steering force. Move **Steering Smoothness** to the right in the Easy view, or raise **Steering Smoothing** (Front Axle) to about 8 ms.
- **ABS Pulse** is the app's own ABS vibration; turn it off if you do not want it.

### The steering is very heavy under braking and at turn-in

Lower **Brake Feel**. Brake Feel and Cornering Feel add up as you release the brake and turn in, especially in slow corners, so tune them together on one whole corner. If the steering also feels light when accelerating out, tick **Do not lighten FFB under power**.

### Braking feels stronger in GT3 or LMP2 cars than in other classes

Tick **Even Brake Feel across car classes** (Braking tab). The built-in profiles that use Brake Feel already have it on.

### The wheel goes light under hard braking in a straight line

Lower **Understeer Effect**, and check whether you are locking a front wheel (**Front Wheel Lightening** in the Braking tab lightens the steering when the fronts lock).

## Grip and slides

### I get no warning before the front washes out

Raise **Understeer Effect** a little (Front Axle tab, or the Easy view). Most built-ins keep it off or low, because some drivers feel it as false understeer. If the steering goes light too early, lower it again, or try **Understeer Curve** above 1.0 to make it lighten later.

### The steering goes light when there is no understeer

Lower **Understeer Effect**, then **Brake Feel** if it happens under braking.

### I feel the rear slide too late, so I catch it late or overcorrect

The app adds cues that tell you the rear is stepping out, on top of the game's own steering force. Start from **e-Sports (smooth)**, which has early rear cues. If you prefer the game's own feel, load **Clean Steering** (mostly the game's force, with light cues) instead. Then, in the **Easy** view:

1. Raise **Rear Step-out Cue**: the pull toward counter-steer as the rear slides. It tells you which way to correct.
2. Raise **Kick Strength**: the short push as the car starts to rotate, the earliest warning.

Raise each a little at a time and lower it again if the wheel starts to shake. In the Advanced view these are **SoP Self-Aligning Torque** and **Rotation Kick** (Cornering and Rear Axle tab). On a weaker wheel, set the strength first (see [weak wheel](#i-have-a-weak-wheel-about-5-nm-or-a-belt-or-gear-wheel-and-the-built-ins-feel-light)): cues that are too faint are easy to miss. The two questions below cover slides under power and when lifting off or braking.

### The rear steps out under power before I feel it

Raise **Power Kick Gain** (Power Oversteer tab), or **Kick Strength** in the Easy view. **SoP Self-Aligning Torque** (or **Rear Step-out Cue** in the Easy view) adds the pull toward counter-steer during the slide.

### The rear steps out when lifting off or braking into a corner before I feel it

Raise **Braking Kick Gain** (Braking tab), or **Kick Strength** in the Easy view, and the **Rear Step-out Cue**. Keep its Threshold at 1.0 (see the wobble question above).

### The wheel pushes back very hard when the car spins, and I have to let go

When the rear lets go, the game itself turns the wheel quickly and strongly toward counter-steer, and the app's rear cues add to that pull. To soften it, lower these in the **Cornering and Rear Axle** tab, one at a time and a little at a time, with a few spins after each change:

1. **SoP Self-Aligning Torque**: the pull toward counter-steer during the slide (**Rear Step-out Cue** in the Easy view). Start here.
2. **Rotation Kick**: the short push as the rear starts to step out (part of **Kick Strength** in the Easy view). Lower it if the first jolt is the problem.
3. **Cornering Feel**: the weight the wheel carries through the slide.

In your wheel's own software, more damping slows the wheel when it spins quickly, at the cost of slightly heavier and slower steering everywhere. A lower maximum strength or a torque limit caps how hard the wheel can pull, at the cost of less punch in the strongest moments. How far to go is your choice; see [your wheel's own software](FFB%20Tuning%20Recommendations.md#your-wheels-own-software-pit-house-fanatec-simucube-simagic-g-hub-and-others). **Master Gain** lowers everything at once, so use it only if the whole feel is too strong.

The app's **Safety** settings do not change this: they react to game stutters and sudden force spikes, not to spins. Letting go of the wheel in a spin is a safe reaction. If the pull is still too strong, send us your profile and a log with a spin or two, so we can see which part pulls hardest.

In RaceRoom, the same applies to **Rear Step-out Cue** and **Kick Strength**.

### Which Rear Align version should I use, Legacy or New (Preview)?

**Legacy** is the default; drivers told us it warns of a rear slide a little earlier. **New (Preview)** pulls toward counter-steer as soon as the rear steps out, and the pull grows with the slide, but steady corners feel lighter. Try both and keep the one you prefer.

### The wheel feels empty in quick left-right changes, or light at turn-in

Raise **Direction Change Weight** (Cornering and Rear Axle tab), or **Cornering Cues** in the Easy view.

### The centre feels vague on straights

Enable LMU's 400 Hz telemetry first: the small forces around centre come through much more clearly. If you still want more, add a little **Center Feel** (General tab; off in every built-in).

## Vibrations and immersion

### Vibrations overpower the steering

Lower **Global Vibrations Strength**. Lock-up, ABS and the steering cues have their own controls (**Lockup Strength**, **ABS Pulse**).

### I want to feel the engine and the gear shifts

Turn on **Engine Vibration** and **Gear Shift** (Vibrations tab or the Easy view), or load the **Immersive** profile. **Hum When Standing Still** and **Click When Standing Still** let you feel them while stopped. Lower **Shift Strength** if the knocks feel too strong.

### There is no lock-up vibration

Turn on **Lockup Vibration** and check that you really lock a wheel: cars with ABS rarely lock.

### Bottoming hits are too strong

Turn off **Bottoming Effect**.

## Messages from the app

### The app says "LMU steering signal is not changing"

LMU is sending an almost constant steering force while the car's force changes. This message only shows with the **In-Game FFB** source, which follows LMU's own force. Check that LMU's force feedback is on and its **Strength** is not 0 %, or switch the Steer Torque Source (Front Axle tab) to **Shaft Torque**, which does not depend on LMU's settings. Versions before 0.8.278 could show this message at high speed on bumpy straights by mistake; update if you use an older version.

### Windows offers no force feedback for this wheel

The app found your wheel and Windows opened it, but Windows offers no force feedback for it, so no app can send forces to it. This is fixed outside the app, usually in the wheel's own software or driver:

1. **Check:** type `joy.cpl` in the Start menu, select your wheel and press **Properties**. Look for a **Force Feedback** tab and try its test effects.
2. **If the tab is missing or the test does not move the wheel:** reinstall the wheel's own software (for Logitech wheels: Logitech G HUB). If that does not help, open **Device Manager**, uninstall the wheel, unplug it and plug it back in.
3. **Keep the wheel's software running**, plug the wheel straight into the PC (not through a USB hub) and close other programs that use the wheel.

The app keeps trying and connects as soon as forces work. If it still does not work, press **Copy details** under the message and paste them into your report, with a log.

### The app shows a notice that LMU runs at 100 Hz

LMU sends its data 100 times a second by default. At 400 Hz the force feels cleaner and quicker. The notice has the steps and a button that opens LMU's settings folder; you can dismiss it.

## The app window

### The app has too many options

Use the **Easy** view (switch at the top of the window): one page with the essential settings, where a few sliders each set several related settings. It opens by itself when you use a built-in profile. Switching views never changes a setting.

### Other programs' overlays (RaceLab, SimHub) flicker while FFB-HUB runs

Since 0.8.288 the window does not redraw while minimised or covered, and redraws only when needed. If overlays still flicker, check **Window Troubleshooting** on the Advanced tab, and tell us, with your version and a log. G-Sync set to full screen only, or turned off, also helped one driver.

### The window is too small or too large for my screen

From version 0.8.310, **View > Interface Size** (Compact, Normal, Large) makes the text and spacing smaller or larger together. In a narrow window each setting name sits above its slider, so names are never cut.

## Profiles, updates and logs

### Which profile should I start with?

**e-Sports (smooth)**, the default, suits most drivers and wheels. The [README](../../README.md#choosing-a-profile-for-lmu-ffb-hub-0840-and-later) compares every LMU built-in. The [tuning recommendations](FFB%20Tuning%20Recommendations.md) suggest an order for trying them.

### Can I keep only the game's own force and add just one effect?

Yes. Load **Game Force Base**: only the game's steering force, with every added effect off. Raise just the effects you want and save the profile under a new name. Leave **Game Force Only** unticked: that checkbox keeps every effect off, which is for comparing, not for adding effects.

### How do I share a profile, or use someone else's?

Use **Export** and **Import** in the profile bar. Profiles are small `.toml` files and keep their balance on any wheel; the app tells you which wheel a profile was made on. After importing a profile made on a much stronger or weaker wheel, adjust **Master Gain**.

### How do I update without losing my settings?

See [Updating to a new version](../../README.md#updating-to-a-new-version-without-losing-your-settings) in the README: copy the **settings-v2** folder next to the new FFBHUB.exe, or extract the new version over the old one.

### How do I record a log to report a problem?

Bind a wheel button to **Start / Stop Logging** (Button Bindings tab), press it when the problem happens and again soon after. Logs are in the `logs` folder next to FFBHUB.exe. [Open a GitHub issue](https://github.com/coasting-nc/LMUFFB/issues), describe what you felt, the car, track, wheel and profile, and attach the log (or a link to it if it is over 25 MB). The [README](../../README.md#recording-a-log-to-report-a-problem) has the details.

### The cues feel faint, or I had to raise many effects a lot

Check your wheel's own software first. Its overall strength, equalizer, inertia, damping, friction and smoothing settings act on everything the app sends. A low strength there together with a low **Master Gain** cuts the strength twice (a low wheel-software strength can be a deliberate safety cap, so raise **Master Gain** first if you want to keep it), and an equalizer with its higher sliders turned down, or high inertia, softens the app's vibrations and kicks. The built-in profiles are made for wheel software that is close to neutral. See [your wheel's own software](FFB%20Tuning%20Recommendations.md#your-wheels-own-software-pit-house-fanatec-simucube-simagic-g-hub-and-others) for what to try, including the MOZA Pit House settings. If you prefer to keep your wheel software's settings, raising the app's cues is fine: that is what the sliders are for.

## RaceRoom

### Which in-game settings should I use in RaceRoom?

Turn off RaceRoom's force feedback (or set its FFB Strength to 0 %), and set the app's **Steer Torque Source** (Front Axle tab) to **Steering Rack** (recommended). RaceRoom's FFB settings then do not change what you feel; use **Steering Rack Gain** and **Master Gain** instead. **Game FFB** follows RaceRoom's own FFB settings.

### What is different from LMU?

- **Profiles:** RaceRoom has its own built-ins; new installs start on **Pure Steering (DD Default)**. Values do not carry over from LMU, so start from a RaceRoom built-in. We are still improving them.
- **Strength:** use **Master Gain** and the steering gains. Steering Scale, Strength Margin and Car Strength are LMU-only and hidden.
- **The Easy view** shows RaceRoom's own sliders once its profile is loaded: **Steering Smoothing**, **Cornering Cues**, **Rear Step-out Cue**, **Kick Strength**, Brake Feel, lock-up, ABS and TC pulses, road and engine feel.
- **Cars differ:** RaceRoom has no per-car strength yet. With the same settings, turn-in weight was fine in the Tatuus F4, a bit heavy in a BMW GT3 and very heavy in an Audi GT3. A profile per class helps.
- **Tuning order and built-ins:** see [RaceRoom in the tuning recommendations](FFB%20Tuning%20Recommendations.md#raceroom) for which built-in to try and a short tuning order.
- **The same ideas apply:** Brake Feel and cornering weight add up at turn-in, the kicks warn of the rear stepping out, and so on. The LMU answers above tell you which kind of control to try.

## If nothing here helps

1. Go back to your saved copy, or to **e-Sports (smooth)**.
2. If the problem remains on a built-in profile, record a log and [open a GitHub issue](https://github.com/coasting-nc/LMUFFB/issues), or post in the [LMU forum thread](https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/).
