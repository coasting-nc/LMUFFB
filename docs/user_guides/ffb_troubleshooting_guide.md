# FFB-HUB troubleshooting: questions and answers

> Updated December 2026 (FFB-HUB 0.8.401). Written mostly for Le Mans Ultimate (LMU); RaceRoom answers are marked, and [RaceRoom](#raceroom) collects the differences. RaceRoom's built-in profiles are still being improved.

> **Your safety:** a force feedback wheel can move suddenly and hurt you. Read [your safety](../../README.md#your-safety) first. This guide describes options and what they cost; what you try is your decision.

Find your question below and try the answer. Each answer says what to change first and what to try next. To see what a control does in detail, look it up in the [guide to every effect](ffb_effects.md). For the order in which to tune, see the [tuning guide](FFB%20Tuning%20Recommendations.md).

**Tip:** you can paste the link to this page and the link to the [guide to every effect](ffb_effects.md) into an AI chat assistant. Then describe what you feel, your wheel, the car and your profile, and ask it what to change. Ask it to answer from these two pages only.

**A setting or tab is not there?** Click **Advanced** at the top left of the app ([more](#i-cannot-find-a-setting-or-a-tab)).

## Before you change anything

1. **Save a copy of your profile** (Duplicate), so you can always go back.
2. **Change one control at a time**, test on the same car, track and corner, and put it back if it does not help.
3. **Start from a built-in profile.** Most problems are easier to fix from a built-in than from a profile with many changes. **e-Sports (smooth)** is the default.
4. **Lower your wheel's strength** before trying anything that could make the forces stronger or let the wheel move more freely, especially on a direct-drive wheel.

## Quick finder

| Topic | Questions |
| --- | --- |
| [Setting up](#setting-up) | Which wheels and games work, G29 and G923, Pit House or other wheel software, VR, wheel disconnects, pedals stick or lag, in-game settings, no force at all, Logitech and TRUEFORCE, no force with another rim or an adapter, wheel rotation (540, 800 or 900 degrees), settings folder, two forces fighting, force goes the wrong way (invert in the app or in LMU), going back to LMU's own force feedback |
| [Strength](#strength) | Too heavy, too light, far too heavy after installing, Master Gain or Steering Scale, less strength without losing detail, strong or weak wheel, crashes hit too hard, one car feels different, too much centring in long fast corners |
| [Kerbs, road and grain](#kerbs-road-and-grain) | Harsh kerbs, grainy road, rattle, pulsing in corners |
| [Oscillation and shaking](#oscillation-and-shaking) | Wheel shakes on straights, on corner exits or when it returns to the centre, wheel sways on bumpy straights in RaceRoom, high-speed shake, pulsing or twitching in one slow corner, cockpit or rig shakes or buzzes |
| [Braking](#braking) | Too much vibration under braking, ABS shake, heavy at turn-in, locking the wheels |
| [Grip and slides](#grip-and-slides) | No understeer warning, rear slide felt too late, rear steps out without warning, wheel pushes back hard in a spin, numb turn-in, outside front wheel not felt, iRacing feel |
| [Vibrations and immersion](#vibrations-and-immersion) | Too much or too little vibration, engine and gear-shift feel, no gear-shift knock, dips and bumps not felt, little difference to LMU's own force |
| [Messages from the app](#messages-from-the-app) | "LMU steering signal is not changing", "Windows offers no force feedback", 100 Hz notice, going back from 400 Hz to 100 Hz, Plugin Mask not found, fewer than 400 updates |
| [The app window](#the-app-window) | Cannot find a setting or tab, Easy and Advanced, too many options, overlays flicker, window too small or too large, window opens on the wrong monitor, button bindings do nothing |
| [Profiles, updates and logs](#profiles-updates-and-logs) | A profile for each car, sharing profiles, a profile from a video feels dead or too strong, older videos and guides, updating, a profile feels different after an update, recording a log, how long a log should be |
| [RaceRoom](#raceroom) | RaceRoom setup and differences, vague centre with Steering Rack |

## Setting up

### Does FFB-HUB work with my wheel and my game?

- **Wheels:** FFB-HUB works with force feedback wheels that Windows recognises, from a Logitech G29, G920 or G923 to strong direct-drive bases. It does not work with gamepads such as an Xbox controller. For a weaker wheel, start with [these settings](#i-have-a-weak-wheel-about-5-nm-or-a-belt-or-gear-wheel-and-the-built-ins-feel-light).
- **Wheel software** (Pit House, SimPro Manager, Fanatec and others): FFB-HUB does not need it to be open. Your wheel may need it to load its own settings. See [which of its effects to turn off](#should-i-turn-off-my-wheelbase-softwares-effects).
- **Games:** Le Mans Ultimate and RaceRoom, on Windows. Other games are not supported yet; more are planned. Linux is not supported.
- **VR:** works. FFB-HUB's on-screen messages do not show in the headset, so bind **Master Gain** to wheel buttons to change the strength while driving.

### My wheel disconnects while driving

First find out whether the wheel itself disconnects (Windows plays its disconnect sound, or the wheel's own software loses it too) or only the force stops.

If the wheel itself disconnects:
1. Connect it directly to the PC, without a USB hub, and try another port and cable.
2. Update the wheel's firmware and software.
3. If it started when you switched LMU to 400 Hz, close LMU and set **Plugin Mask** to **2** (200 Hz), or back to **4** (100 Hz). Use only 1, 2 or 4.
4. **If your rim has lights or a display:** turn off LMU's options for them (**Use LED** and **Use Hardware Display**; the names can differ between versions). This cured a Thrustmaster T598 that disconnected in LMU.
5. In LMU, set **Force Response** (Advanced tab) to **Direct**, if it is on something else, and try again. We do not know yet whether it helps with disconnects.
6. Drive a session without FFB-HUB. If it still disconnects, the app is not the cause.

If it still happens with FFB-HUB only, please tell us your wheel, its firmware and your FFB-HUB version, and [send a log](#how-do-i-record-a-log-to-report-a-problem) of a drive in which it happened.

### My pedals stick or lag while FFB-HUB runs

A few drivers reported this with older versions, and we do not know the cause yet. Try these in order:
1. Update FFB-HUB.
2. Set **Force Response** (Advanced tab) to **Direct**, if it is on something else.
3. Connect the pedals to their own USB port on the PC, not to a hub shared with the wheel.

If it still happens, please tell us your wheel, your pedals and how they are connected, and [send a log](#how-do-i-record-a-log-to-report-a-problem) of a drive in which it happened.

### Which in-game FFB settings should I use in LMU?

**Short answer: whatever you like.** With the default **Shaft Torque** source (Front Axle tab, Steer Torque Source), LMU's own FFB settings do not change what you feel through FFB-HUB, so you can keep the settings you use when you drive without the app. You do not need to change them each time you switch between FFB-HUB and LMU's own force feedback. You also do not need to turn LMU's force feedback off or set its Strength to 0 %; older guides and videos said so, but that advice is out of date.

| LMU setting | Do you need to change it? | What it changes with FFB-HUB |
| --- | --- | --- |
| **Strength, Steering Torque Sensitivity, Minimum Steering Torque, Smoothing** | **No**, with Shaft Torque | Nothing you feel. One small extra: when you drive a car FFB-HUB does not know yet, it learns that car's strength while LMU's Sensitivity is 100 % and Minimum Steering Torque is 0 % (any Strength above 0 % works). With other values it uses a typical strength for the car's class, and you can set **Car Steering Strength** yourself if that car feels too heavy or too light. The new strength is used once the car stands still, never while you drive, and a note in the app tells you. |
| The same settings, with the **In-Game FFB** source | **Your choice** | With In-Game FFB, LMU's settings shape the force you feel, as they do without the app. For LMU's plain force, use Strength 100 %, Sensitivity 100 %, Minimum Steering Torque 0 % and Smoothing 0, and set the strength in FFB-HUB. |
| **Use Constant Steering Force Effect** (not in every LMU version; users of LMU 1.5 no longer find it) | **No.** Turning it off is optional | While you drive, FFB-HUB controls the wheel. LMU can take it back for a moment when you leave or enter the car, or when a menu takes focus, and FFB-HUB takes it back within a few thousandths of a second. Turning this off may avoid a short bump at those moments; we have not seen a difference you can feel. |
| **Use vendor specific Force Feedback** and **TRUEFORCE** (Logitech wheels) | **Yes, if** you feel no force from FFB-HUB, or a second force. Otherwise no | With these on, LMU can keep control of a Logitech wheel, so FFB-HUB's force does not arrive, or LMU adds its own vibrations. **Restart LMU after changing them.** You can turn them on again when you drive without FFB-HUB. |
| **400 Hz telemetry** (Plugin Mask = 1 in LMU's Settings.JSON) | **Optional, recommended** | A cleaner, quicker force. The [README](../../README.md#installation--configuration) has the steps, and the app shows a notice while LMU runs at 100 Hz. 100 Hz works fine too. |
| **Invert Force Feedback** | **No** | Nothing you feel with FFB-HUB. Leave it as LMU needs it when you drive without the app, and use **Invert FFB Signal** in FFB-HUB. |
| **Borderless display mode** (or VR) | **Recommended** | It avoids the game minimising, and lets FFB-HUB's on-screen messages show over the game. It does not change the force. |

If you feel two forces fighting, or the wheel feels odd after a pit visit, see [the wheel feels like two forces are fighting](#the-wheel-feels-like-two-forces-are-fighting).
### The wheel's rotation does not change with the car

FFB-HUB does not change how far your wheel turns. **Steering lock from the game** only reads the car's steering lock. Set the rotation in your wheel's own software.

### Which wheel rotation should I use (540, 800, 900)?

**Any of them works with FFB-HUB.** The app does not change the rotation, and the rotation does not change how strong its steering force is.

- **To start:** set the same number in LMU and in your wheel's own software, for example 900 in both.
- **Quicker or calmer steering:** if a full turn of the car's steering needs less movement of your wheel, the car reacts more to the same movement. That can feel more direct, or nervous. More rotation feels calmer.
- **Try one change at a time,** on the same car and corners, because it changes the feel of the car more than the feel of the force.

### The wheel has no force at all

**Logitech wheel in LMU?** Try this first: turn off **Use vendor specific Force Feedback** and **TRUEFORCE** in LMU's force feedback settings, then close and restart LMU. Put **Master Gain** back to its usual value before you test, because the force can return suddenly.

1. Check that **FFB Device** (General tab, Game and Wheel) is your real wheel, not a pedal set or button box.
2. Check that the status line says **Connected to LMU** (or RaceRoom), and that the game is on track, not in a menu.
3. Check **Master Gain** and your wheel software's own strength: neither should be very low.
4. If the app says **"Windows offers no force feedback for this wheel"**, see [that question](#windows-offers-no-force-feedback-for-this-wheel).
5. Close other programs that may take over the wheel.
6. If it works with one rim but not with another, see [the next question](#no-force-with-another-brands-rim-or-an-adapter).

### No force with another brand's rim or an adapter

One user with a Logitech G Pro had normal force with the Logitech rim, but none from FFB-HUB with another brand's rim on an adapter, although the app showed that it was connected. Step 2 solved it for them. The restart matters: without it the change may not take effect. If step 2 does not help, the other steps show where the force stops:

1. **Put Master Gain and Invert FFB Signal back to your usual values** before you test. If you raised Master Gain because you felt nothing, the wheel can be very strong when the force returns.
2. **In LMU's force feedback settings,** turn off **Use vendor specific Force Feedback** and **TRUEFORCE**, if your LMU version shows them. Then close and restart LMU.
3. **Unplug the rim's own USB cable,** if it has one, and restart the wheelbase, the game and the app. The rim's buttons will not work during this test.
4. **Test without the app and the game:** close both, type `joy.cpl` in the Start menu, select your wheel, press **Properties** and try the test effects in the **Force Feedback** tab. Hold the wheel.
5. **If the test does nothing either,** no app can reach the wheel with that rim. Update the base and the adapter in the wheel's own software, and ask the wheel's maker.
6. **Tell us which step helped,** or send us a short log with each rim.

### The app says it cannot set up or save its settings folder

The FFB-HUB folder is somewhere Windows does not let it write, for example inside `C:\Program Files`, or in a folder that a cloud service keeps in sync. **Move the whole FFB-HUB folder to a normal folder**, such as Documents or Downloads, and start it again.

### The wheel feels like two forces are fighting

Something else is probably sending forces to the wheel too. A force that drops out every few seconds can have the same cause. Try these in order:
1. In LMU, turn off **Use Constant Steering Force Effect** (if your LMU version has it) and, on Logitech wheels, **TRUEFORCE** and **Use vendor specific Force Feedback**. Then restart LMU.
2. In RaceRoom, turn off RaceRoom's force feedback, or set its FFB Strength to 0 %.
3. Close any other program that sends forces to the wheel.
4. If it started after a pit visit, go to the menu and back on track.
5. If it still happens, set LMU's FFB Strength to 0 % as a test, with the Shaft Torque source. If that cures it, tell us with a log, because it helps us find the cause.

### The force goes the wrong way (the wheel pushes away from centre)

Change **Invert FFB Signal** in FFB-HUB (General tab, or the **Strength** panel of the Easy view; click the panel's name if it is folded) while parked, with the strength low and your hands clear of the wheel, and check at low speed before driving. It is on by default, and most wheels need it on, so try the wheel first.

**In LMU you do not need to change anything:** its own **Invert Force Feedback** setting only matters when you drive without FFB-HUB. It does not change the force you get from the app, so leave it as it is.

### Does FFB-HUB change my wheel or LMU for good? How do I go back?

**No. You can go back at any time.**

- **Your wheel:** FFB-HUB saves nothing in the wheelbase or in its software (for example Pit House). Your settings there stay as you made them. If you want to try other values there for FFB-HUB, save your current ones as a preset first.
- **LMU's force feedback settings:** FFB-HUB does not change them, and you do not need to change them either.
- **LMU's 400 Hz setting** is the one thing that stays when FFB-HUB is closed, and only if you switched it on. See [how to go back to 100 Hz](#how-do-i-go-back-from-400-hz-to-100-hz).

To drive with LMU's own force feedback again, close FFB-HUB and then start LMU. If you turned off Logitech options in LMU for FFB-HUB, turn them on again.

### Should I turn off my wheelbase software's effects?

**For the most detail, try them at 0 or very low, then add back what you like.** This covers detail or texture boost, damper, friction, inertia and smoothing. FFB-HUB already shapes the force, and the wheel feels cleaner when the base adds nothing of its own. It can also make the wheel less grainy: a MOZA R5 driver got clearly more detail and lost the grain by setting all of Pit House's own effects to 0.

**Damper, friction and inertia are a trade-off, and a matter of taste.** At 0, or very low, you may feel more detail. Some drivers prefer the calmer, heavier wheel that a little of them gives.

**They also calm the wheel, so lowering them has a safety side.** With less damper and friction, the wheel can move faster and swing more easily, for example when you let go, spin or crash. They do not limit the strongest force: the strength or torque limit in your wheel's software is for that. If your wheel's maker recommends a minimum, keep it. If you want to try lower values:
1. **Lower the strength first,** and change one setting at a time, in small steps.
2. Drive slowly, then at normal speed. If the wheel swings by itself or feels harder to control, go back to your old values.
3. Raise the strength again step by step.

To decide what to keep:
1. Drive the same few corners with the low values, then with your usual ones.
2. Notice the small things: road texture, the first moment of a slide, the vibration near the braking limit. Are they weaker with your values?
3. Keep what you prefer: the detail or the feel. Very low values may make no difference you can notice, because your hands already steady the wheel.

If a problem appears with everything off, fix it in FFB-HUB first, because its controls keep more of the detail:
- **Grainy road:** see [the road feels grainy](#the-road-feels-grainy-especially-with-lmu-at-400-hz).
- **The wheel swings by itself:** try **Shake Guard** (General tab). If it still swings, add a little damper in the wheel's software.

## Strength

### Everything is too heavy, or too light

Use **Master Gain**. It scales everything together: steering, the added cues and the vibrations. Keep **Wheelbase Max Torque** at the maximum your wheel really gives; do not use it as a strength control. Most of the force does not change with it, but the damping does.

### The steering is far too heavy right after I installed the app

In versions 0.8.40 to 0.8.302, a new installation could start with far too much force in Le Mans Ultimate. The weaker your wheel, the stronger the effect. Newer versions start new installations correctly, but they do not change settings you already have. To correct it:

1. Hold the wheel firmly, or lower its strength in the wheel's own software, until this is fixed.
2. Check that **Wheelbase Max Torque** (General tab) is right for your wheel.
3. If you have changed other settings, note them down.
4. With LMU selected in the app, choose your built-in LMU profile again in the profile list, for example **e-Sports (smooth)**. If it is already selected, choose another one first and then yours. This sets the right strength for your wheel.
5. Set the strength you like with **Master Gain**.

### Should I use Master Gain or Steering Scale to set the strength?

Use **Master Gain** for the overall strength. It makes everything stronger or weaker together, so the profile keeps its feel. **Steering Scale** (General tab) changes the steering, the car-motion cues (Cornering Feel, the rear and rotation cues) and the vibrations of the profile together, but not the damping; leave it at the profile's value unless you want that balance changed. For lighter steering with the same cues and vibrations, lower **Steering Shaft Gain**: this also helps if small details become too faint at a low Master Gain. Keep **Wheelbase Max Torque** at your wheel's real rating.

The Nm figure under Steering Scale (Effective scale) is a reference, not the force you feel: Master Gain and Strength Margin lower it, and the added effects come on top. The **Force Meter** (General tab) shows how much of your wheel's force is in use and how often it hits the limit. See the [strength controls guide](FFB_Strength_UI_Guide.md).

### I have a strong wheel (about 20–25 Nm) and the built-ins feel heavy

Lower **Master Gain** by about 30 %: from 40 % to about 28 % in e-Sports (smooth), Clear Cues All-Round, e-Sports and Immersive; from 44 % to about 31 % in Balanced Feel and Pure Cornering. Drivers on strong wheels settled at about 5 Nm at the heaviest steering. Keep Wheelbase Max Torque at the real rating.

### I have a weak wheel (about 5 Nm, or a belt or gear wheel) and the built-ins feel light

Raise **Master Gain** step by step, up to about 80–100 %. Higher values add weight in normal corners, but the hardest corners then go flat at the wheel's limit. If road, lock-up or other vibrations feel too faint, raise **Minimum Vibration Strength** (General tab, Wheelbase Configuration; LMU only). In RaceRoom, raise the vibration you miss instead, for example **Road Details** or **Slide Rumble**. On a Thrustmaster T300 or similar belt or gear wheel (for example Logitech G29, G920 or G923), also try the **T300 Default** profile; on a weaker direct-drive wheel keep the other built-ins.

### One car feels heavier or lighter than the others

**In RaceRoom,** change **Car Steering Strength** for that car (Front Axle tab or the Easy view, also while driving, or with a wheel button). Every car starts at 100 %, the strength RaceRoom gives it, and a higher value makes the steering heavier. It changes the steering only; kicks, slides and vibrations keep their strength. The app remembers it for that car on your computer, for every profile. If **all** cars feel too heavy or too light, use **Master Gain** instead.

**In LMU,** each car starts at a similar strength automatically. If one car still feels different, change **Car Steering Strength** for that car (Front Axle tab or the Easy view, also while driving, or with a wheel button). 100 % is the automatic strength, and a higher value makes the steering heavier. (In versions before this change the slider worked the other way round; your cars keep the strength you gave them.) The app remembers it for that car on your computer, for every profile. If **all** cars feel too heavy or too light, use **Master Gain** instead.

### The wheel pulls to the centre too much in long, fast corners

Lower **Cornering Feel** first, in small steps (for example from 17 to 10 %): with e-Sports (smooth) it is the largest cue in these corners. If it is still too much, lower **SoP Self-Aligning Torque Strength**, but keep some of it, because it also tells you about the rear. If the wheel is too heavy in every corner, lower **Master Gain** instead.

### Crashes hit the wheel too hard

Lower the maximum strength or the torque limit in your wheel's own software: it acts on every force, crashes included. Lowering **Master Gain** also softens crashes, together with everything else. No setting makes a crash harmless for your hands: when one is unavoidable, let go and keep your hands and thumbs clear of the wheel.

### Details disappear in fast corners; the wheel hits a flat "wall"

The force is reaching its limit. Lower **Master Gain** a little, or lower the strongest added effect (often **Cornering Feel** or **Cornering Weight**, or **Cornering Cues** in the Easy view). The **Force Meter** (General tab; View > Force Meter keeps it on screen) shows how often the limit is reached.

### The steering is strong but the added effects are faint (or the other way round)

Change the balance with **Steering Shaft Gain** (or **In-Game FFB Gain** with the In-Game FFB source): lower it for more effects compared with the steering, raise it for more steering. **Game Force Only** (Front Axle, or the Easy view) lets you feel the game's force alone, to compare.

### The steering got weaker after a visit to the pits, or after the race finished

Some drivers have reported weaker steering, or none, after pit stops or after the finish line. **Update first:** versions up to 0.7.945 could weaken the steering after the end of a race, and that is fixed. If it still happens, record a log (see [recording a log](#how-do-i-record-a-log-to-report-a-problem)) and report it. Leaving to the menu and going back on track usually restores the force.

### I lowered the strength in my wheel's own software. What do I enter as Wheelbase Max Torque?

What your wheel gives with that setting: a 25 Nm wheel at 60 % gives 15 Nm. **Tools > Quick Setup: Your Wheel...** asks for both numbers and works it out. Do it again when you change the strength in the wheel's software. This is used in Le Mans Ultimate; RaceRoom does not need it.

### I set Wheelbase Max Torque higher to get more headroom, and the effects became weak

Put **Wheelbase Max Torque** back to the maximum your wheel really gives. A value far above your wheel makes the damping much weaker, and with some older or shared profiles the steering too. For headroom, lower **Master Gain** or raise **Strength Margin** instead.

## Kerbs, road and grain

### Kerbs feel too harsh (sharp jolts)

1. Try **Kerb Softening (Preview)** (Front Axle tab, below Steering Smoothing). It works on kerbs, verges and grass and leaves the road as it was. It takes the edge off sharp hits. The longer shaking while you ride a kerb stays; a lower **Master Gain** reduces that, together with everything else. Start at 100 %.
2. With LMU at 400 Hz, set **Force Response** (Advanced tab) to **Direct** if it is on **Instant**. Direct is as in earlier versions; Instant lets you feel more of the short, sharp hits.
3. Or set **Steering Force Response** (Front Axle) to **Responsive** instead of Direct: softer kerbs with almost no delay.
4. For the softest kerbs, choose **Smooth**: the whole steering force then comes about 5 ms later at LMU 400 Hz (7.5 ms at 100 Hz). The delay is shown below the setting.
5. In the Easy view, move **Steering Smoothness** to the right.

**Kerb Calming** only calms the rear counter-steering cue on kerbs; it does not soften the kerb jolts themselves. Some cars, for example the BMW M4 and the Corvette LMGT3, have stronger kerb jolts of their own in LMU than other GT3 cars.

### The road feels grainy, especially with LMU at 400 Hz

At 400 Hz the game sends finer detail. Try, in this order:
1. **Steering Force Response** and **Force Response** on **Responsive** instead of Direct or Instant.
2. **Grain Smoothing (Preview)** (Front Axle): calms the fine grain on normal road and keeps kerbs, grass and gravel at full strength. It adds a little delay, shown under the slider.
3. **Steering Smoothness** to the right in the Easy view.

Going back to LMU's 100 Hz is also fine; the 400 Hz notice is only advice.

### The wheel rattles or clicks, like a coin in a washing machine

Set **Force Response** (Advanced tab) to **Responsive**, add a little **Kerb Softening (Preview)** and **Grain Smoothing (Preview)**. One AccuForce driver said this made the rattle "very, very faint". The built-in profiles do not come with these settings: they all use **Instant** for Force Response, and only **Latest Features (Preview)** has Grain Smoothing on. **Responsive** makes every force about 2.5 ms later.

### I feel a rhythmic pulsing when coasting through corners

In LMU, a pulsing that follows the speed of the front wheels comes from the car's own steering force in the game, not from an FFB-HUB effect; it is there even with **Game Force Only**. If it bothers you, lower the bands around 25–30 Hz in your wheelbase software's equalizer, if it has one. The grip, understeer and slide cues sit well below those bands, so you lose none of them.

### Kerbs feel numb, or the wheel feels numb over bumps

**In LMU, if the whole wheel went limp for a moment on a hard kerb,** use a version after 0.8.302: there the steering stays with you over the kerb.

Lower **Kerb Softening** and **Kerb Calming** if you raised them, and set **Steering Force Response** to **Direct** for the most detail. Some cars feel numb over kerbs in LMU's own force too; **Road Details** (Vibrations tab) adds a road and kerb texture on top.

## Oscillation and shaking

### The wheel shakes by itself on fast straights, or jerks when leaving fast corners

These steps also help when the wheel swings as it returns to the centre.

1. Hold the wheel at speed: most wheels swing when released. If it swings so hard that you cannot control it, let go, keep clear and switch the wheel off.
2. Lower **Rotation Kick** (for example to 10–15 %) and **SoP Self-Aligning Torque**. In the Easy view, lower **Rear Step-out Cue** and **Kick Strength**.
3. Lower **Cornering Feel** if it is high.
4. Lower **Direction Change Weight** if the first degrees of turn-in also feel heavy.
5. Try **Shake Guard** (General tab): it calms the wheel only when it starts swinging by itself.

### In RaceRoom, the wheel sways or gets pushed at bumps on straights

Bumps used to push a strong wheel slowly to one side, most of all with a high **Road Gain**. In versions after 0.8.302 Road Details does this less, and small road detail comes through a little more clearly.

1. Update the app. You do not have to change your profile.
2. If the wheel still sways, lower **Road Gain** (Vibrations tab) and see whether it gets better. That tells you whether it is the cause.
3. If it stays the same with Road Details off, try the steps in the answer above.

If it still sways after that, please send us a log of a few laps and tell us your wheel and car.

### The wheel shakes in a straight line at very high speed (for example in a Hypercar)

Raise **Activation Threshold** under Rotation Kick (Cornering and Rear Axle tab), or lower **Rotation Kick**. With a threshold of 0 the kick reacts to the smallest movements at high speed.

### The wheel pulses or twitches in one slow, tight corner

For example in the last chicane at Spa, a few pulses a second while you hold a lot of steering. Turn on **Game Force Only** and drive the corner again. If the pulsing is still there, it comes from the car in LMU, not from an FFB-HUB effect. In recordings of the McLaren LMGT3 from two drivers it was much stronger on the laps with the slowest entry and the most steering, so try braking a little earlier and turning the wheel less. A higher **Master Gain** makes it only as much stronger as everything else.

### The wheel wobbles on banking or fast corners after I changed the Braking Kick

Put **Braking Kick Threshold** and **Unload Sens.** back to 1.0, as in the built-in profiles. A low threshold together with a high Unload Sens. makes the kick switch on and off. Raise **Braking Kick Gain** gently instead.

### Violent shaking or oscillation in general

**Stop first.** If you cannot control the wheel, let go, keep clear and switch it off or press its emergency stop.

Then lower **Master Gain** clearly and check that **Wheelbase Max Torque** matches your wheel. If you had lowered damping or friction in your wheel's software, put them back. Next, lower the kicks and **SoP Self-Aligning Torque**. If it still happens on a built-in profile, record a log and report it.

### My cockpit or rig shakes or buzzes

Every rig has a buzz it picks up easily, and then even fine vibrations make it shake. First check that all bolts are tight. Then try one change at a time:

1. **If your wheel's software has an equalizer** (for example MOZA Pit House), lower the highest slider first, then the next one, until the shaking stops. Keep the lower sliders up: they carry most of the road and the braking vibration. All sliders at 100 % is a starting point, not a must.
2. **Mostly on kerbs:** in LMU, raise **Kerb Softening (Preview)** (Front Axle tab). If kerbs still buzz, try a little **Steering Smoothing** (same tab) as well: the steering then reacts slightly later and loses a little road detail.
3. **Also on normal road:** in LMU, raise **Grain Smoothing (Preview)** (Front Axle tab). It adds a little delay, shown under the slider.
4. **Only when one of the app's vibrations is active:** lower that one, for example **Lockup Strength** (Braking tab) if it shakes under braking.

If the wheel itself swings from side to side, these steps do not help: see [the wheel shakes by itself](#the-wheel-shakes-by-itself-on-fast-straights-or-jerks-when-leaving-fast-corners).

### The wheel shakes when stopped or at very low speed

Raise **Stationary Damping** (General tab).

## Braking

### Too much vibration while braking

- Lower **Lockup Strength** (Braking tab, or the Easy view), for example to 20 %. On **Lock-up Slip**, move the left marker right so it starts later, and the right marker right so it reaches full strength later.
- **No ABS vibration on a car?** The app's **ABS Pulse** plays only while the car's ABS works. A car without ABS, or with ABS set to 0 in the car, gives none; for those, use **Lockup Vibration**.
- **A rattle when ABS works** can come from two places. First lower **Pulse Gain** beside **ABS Pulse** (Braking tab), the app's own ABS vibration, or turn **ABS Pulse** off (also in the Easy view). If the rattle stays, it is in the game's own steering force: move **Steering Smoothness** to the right in the Easy view, or raise **Steering Smoothing** (Front Axle) to about 8 ms.

### The steering is very heavy under braking and at turn-in

Lower **Brake Feel**. Brake Feel and Cornering Feel add up as you release the brake and turn in, especially in slow corners, so tune them together on one whole corner. If the steering also feels light when accelerating out, tick **Do not lighten FFB under power**.

### Braking feels stronger in GT3 or LMP2 cars than in other classes

Tick **Even Brake Feel across car classes** (Braking tab). The built-in profiles that use Brake Feel already have it on.

### The wheel goes light under hard braking in a straight line

Lower **Understeer Effect**, and check whether you are locking a front wheel (**Front Wheel Lightening** in the Braking tab lightens the steering when the fronts lock).

### Brake Feel Smoothing is at 0, but its latency shows red

You have version 0.8.302 or older, where **Weight Shift Smoothing** (Grip tab) also delays Brake Feel and counts in that number. Set it to 0 and the latency goes to 0. In newer versions Brake Feel has only its own slider. Updating keeps your feel, so the old value then shows in **Brake Feel Smoothing**: set it to 0 there for the earliest cue. If **Brake Feel** itself is at or near 0, you will hardly notice a difference.

### I keep locking the wheels under braking

FFB-HUB cannot change your brakes; it can only help you feel the lock-up sooner. Turn on **Lockup Vibration**, or try the **Clean Steering + Lock-Up** profile, and ease the pedal when the vibration starts. If you lock the wheels at any pedal pressure, check your pedal calibration and the car's brake settings in the game.

## Grip and slides

### I get no warning before the front washes out

Raise **Understeer Effect** a little (Front Axle tab, or the Easy view). Most built-ins keep it off or low, because some drivers feel it as false understeer. If you use a lot of **Cornering Feel** or **Cornering Weight**, their extra weight can partly hide the front going light: raise Understeer Effect, or lower those a little. If the steering goes light too early, lower it again, or try **Understeer Curve** above 1.0 to make it lighten later.

In LMU the steering already goes lighter by itself when the front slides wide, even with Understeer Effect at 0. The effect makes that clearer and deeper. If the wheel feels empty once the front slides, lower it. In RaceRoom the game's own steering lightens much less, so there the effect makes more of a difference.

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

In your wheel's own software, more damping slows the wheel when it spins quickly, at the cost of slightly heavier and slower steering everywhere. A lower maximum strength or a torque limit caps how hard the wheel can pull, at the cost of less punch in the strongest moments. What you choose is up to you; see [your wheel's own software](FFB%20Tuning%20Recommendations.md#your-wheels-own-software-pit-house-fanatec-simucube-simagic-g-hub-and-others). **Master Gain** lowers everything at once, so use it only if the whole feel is too strong.

The app's **Safety** settings do not change this: they react to game stutters and sudden force spikes, not to spins. If you cannot hold the wheel comfortably in a spin, let go and keep your hands clear until it stops. If the pull is still too strong, send us your profile and a log with a spin or two, so we can see which part pulls hardest.

In RaceRoom, the same applies to **Rear Step-out Cue** and **Kick Strength**.

### Which Rear Align version should I use, Legacy or New (Preview)?

**Legacy** is the default; drivers told us it warns of a rear slide a little earlier. **New (Preview)** pulls toward counter-steer as soon as the rear steps out, and the pull grows with the slide, but steady corners feel lighter. Try both and keep the one you prefer.

### The wheel feels empty in quick left-right changes, or light at turn-in

Raise **Direction Change Weight** (Cornering and Rear Axle tab), or **Cornering Cues** in the Easy view.

### I want to feel the outside front wheel load up in corners

In the Cornering and Rear Axle tab, raise **Cornering Weight** a little at a time: the wheel gets heavier as the outside front tyre takes more load. If it gets too heavy, lower **Master Gain**. Too much can hide the front going light, or make the wheel shake by itself on fast straights. For dips, see [dips and bumps](#i-cant-feel-dips-or-bumps).

### The centre feels vague on straights

**In RaceRoom,** see [the centre feels vague with Steering Rack](#the-centre-feels-vague-with-steering-rack).

Enable LMU's 400 Hz telemetry first: the small forces around centre come through much more clearly. If you still want more, add a little **Center Feel** (General tab; off in every built-in).

### How do I get closer to the feel of iRacing?

Raise **Cornering Weight** a little at a time: the wheel then gets heavier as the car leans into a corner. Too much can make the wheel shake by itself on fast straights. The two games feel different by themselves, so this brings the feel closer, not identical.

## Vibrations and immersion

### Vibrations overpower the steering

Lower **Global Vibrations Strength**. Lock-up, ABS and the steering cues have their own controls (**Lockup Strength**, **ABS Pulse**).

### I want to feel the engine and the gear shifts

Turn on **Engine Vibration** and **Gear Shift** (Vibrations tab or the Easy view), or load the **Immersive** profile. **Hum When Standing Still** and **Click When Standing Still** let you feel them while stopped. Lower **Shift Strength** if the knocks feel too strong.

If you feel no knock at all:
1. Check that the **Gear Shift** box itself is ticked, and raise **Shift Strength**. For downshifts, raise **Downshift Feel** too.
2. Tick **Click When Standing Still**, stop on track and go from neutral into first. You should feel a small click.
3. **With an H-shifter,** a slow shift gives no knock at the moment: it needs the next gear within about half a second.

If you shift with paddles and still feel nothing, please [send a log](#how-do-i-record-a-log-to-report-a-problem) with a few shifts.

### I can't feel dips or bumps

- **Dips and compressions** (for example Reid Park at Mount Panorama): tick **Dip Compression Feel** (Cornering and Rear Axle tab) and set it to about 20 to 30 %. At a few percent you will hardly notice it. It works only when the car is pressed down, not on small bumps.
- **Bumps and road surface:** raise **Road Details** (Vibrations tab).
- **Your wheel's own software** can hide both: a low overall strength, strong smoothing, or an equalizer that lowers the higher bands.

### I feel little difference to LMU's own force feedback

At the same overall weight, the built-ins feel similar in steady corners, and the road can feel a little smoother. The differences are in short moments. First check that your wheel's own software does not hide them: a flat equalizer, and [smoothing, inertia, damper and friction low](#should-i-turn-off-my-wheelbase-softwares-effects). Then look for these:

- **Accelerating out of a slow corner:** **Power Kick** gives a short push toward counter-steer as the rear tyres start to spin. Too faint? Raise **Power Kick Gain**.
- **The rear sliding with the throttle closed:** **SoP Self-Aligning Torque** pulls toward counter-steer more and more as the rear goes. Raise it a little to feel it earlier. It also adds a little weight in corners.
- **Braking hard:** **Lockup Vibration** builds up toward the braking limit. Too faint? Raise **Lockup Strength** in small steps.
- **More road feel:** lower **Cornering Feel** a little, then raise **Master Gain** until the weight is right again.

### There is no lock-up vibration

1. **Turn on Lockup Vibration** (Braking tab).
2. **Check that you really lock a wheel.** Cars with ABS rarely lock, and squealing tyres often mean that you are at the limit of grip, not past it.
3. **Too faint?** Raise **Lockup Strength** step by step. On a lighter wheel, such as a Thrustmaster T300, the low setting of the e-Sports profiles can be too faint to feel. Go up in steps, and back down if the vibration covers the steering. **Global Vibrations Strength** does not change it. High damping, friction or inertia in your wheel's own software can cover it, so set those low first.
4. **A lock-up feels the same as normal hard braking?** With **Progressive Lock-up Cues (Preview)**, open **Advanced Lock-up Cue Settings** and raise **Lock-Up Alarm Balance** and **Over-Braking Balance**, for example to 2. Lock-ups then stand out more, and normal braking feels nearly the same. If normal braking is still too busy, lower **Approach Balance**.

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

The app keeps trying and connects as soon as forces work. If it still does not work, take a screenshot of the message and add it to your report, with a log.

### The app says LMU is set to 400 Hz but sends fewer updates

A rate a little below 400 (mostly above 380) is normal. If it is lower, keep the FFB-HUB window open: the rate can drop while it is minimized. It can stay behind the game, and you can untick **Always on Top**. Close other programs that use a lot of the processor, and check that you have the latest version. If the rate still drops with the window open, [record a log](#how-do-i-record-a-log-to-report-a-problem) and report it.

### The app shows a notice that LMU runs at 100 Hz

LMU sends its data 100 times a second by default. At 400 Hz the force feels cleaner and quicker. The notice has the steps and a button that opens LMU's settings folder; you can dismiss it.

- **The automatic button:** press **Switch LMU to 400 Hz automatically**, then close LMU. The change is made only while LMU is closed. Start LMU again afterwards.
- **By hand, and you cannot find Plugin Mask?** The file is long: press Ctrl+F in the text editor and search for "Plugin Mask" with the space. Check that you opened **Settings.JSON** in `UserData\player`. The value is **1**. Still not there, for example after a new installation of LMU? Restart the PC, open the file again and search once more; that solved it for one driver.

### How do I go back from 400 Hz to 100 Hz?

400 Hz is a setting of LMU, not of your wheel. It is optional: FFB-HUB also works at 100 Hz. LMU keeps the setting when FFB-HUB is closed, until you change it back:

1. Close LMU.
2. Open **Settings.JSON** in LMU's `UserData\player` folder with a text editor.
3. Set **Plugin Mask** back to **4**, save the file and start LMU.

Right after the automatic switch you can also press **Undo** in the same window.

The setting is meant for apps that use LMU's data. We have not measured whether it changes LMU's own force feedback. If LMU feels different to you without FFB-HUB, set it back to 4.

## The app window

### I cannot find a setting or a tab

For example **Cornering Feel**, or the **Cornering and Rear Axle** tab. The app has two views, and the **Easy** view shows only the main settings.

1. At the top left, above the tabs, click **Advanced**. In a narrow window, or with the profile row folded, the two buttons show only icons: one slider is **Easy**, three sliders is **Advanced**.
2. All tabs appear. Open the one named in the guide.
3. Click **Easy** to go back. Switching never changes a setting.

**Prefer to stay in the Easy view?** Use the nearest slider there: **Cornering Cues** for Cornering Feel, **Rear Step-out Cue** for SoP Self-Aligning Torque, **Kick Strength** for the three kicks.

### The app has too many options

Use the **Easy** view (**Easy** at the top left; a button with one slider when the window is narrow or the profile row is folded): one page with the essential settings, where a few sliders each set several related settings. It opens by itself when you use a built-in profile. Switching views never changes a setting.

### Other programs' overlays (RaceLab, SimHub) flicker while FFB-HUB runs

Since 0.8.288 the window does not redraw while minimised or covered, and redraws only when needed. If overlays still flicker, make sure **Redraw the window only when needed** is on (Advanced tab, **Window Troubleshooting**), then try these:

- In RaceLab, turn on hardware acceleration and the overlay V-Sync. This helped one driver most.
- Set G-Sync to full screen only. This made it less bad for the same driver.
- Test in a race, not only in practice: that driver saw the flicker only in the main race.

If it still flickers, tell us your version, whether it also happens with FFB-HUB minimised, and send a log from that race.

### The window is too small or too large for my screen

In versions newer than 0.8.302, **View > Interface Size** makes the text and spacing smaller or larger together. Pick **Compact**, **Normal** or **Large**, or go in small steps with **Larger** (Ctrl and +) and **Smaller** (Ctrl and -). Ctrl and 0 goes back to Normal. In a narrow window each setting name sits above its slider, and long names continue on a second line. The app keeps the window as narrow as you made it, down to 240 pixels.

### The window does not open on my second monitor

In versions newer than 0.8.302, the window opens again on the monitor where you closed it. If that monitor is not connected, it opens on your main screen.

In 0.8.302 and older, it always opens on your main screen. Press **Windows + Shift + Left** or **Right arrow** to move the window to the next monitor. Its size is kept.

### My button bindings do nothing

1. **Check whether the value changes.** Bind a button to **Master Gain**, press it a few times while driving, then look at the value in the app. In VR and in exclusive fullscreen the confirmation message does not show over the game, so a binding can work without you seeing it.
2. **In RaceRoom, try it while you are driving.** Bindings do not act in the game's menus unless the FFB-HUB window is in front.
3. **Assign the button again** in the **Button Bindings** tab, with the wheel you drive with.

If the value still does not change, tell us your wheelbase, the game, your FFB-HUB version and whether you drive in VR, and send a log.

## Profiles, updates and logs

### Can the app load a profile for each car?

Yes, in both games. Sit in the car, select the profile, and choose **Profile > Bind to current car**. The app then loads it whenever you drive that car model.

Most drivers do not need this: one profile fits most cars, and **Car Steering Strength** makes a single car lighter or heavier. It is useful if you want one car to feel different altogether.

### Which profile should I start with?

**e-Sports (smooth)**, the default, suits most drivers and wheels. The [README](../../README.md#choosing-a-profile-for-lmu) compares every LMU built-in. The [tuning guide](FFB%20Tuning%20Recommendations.md) suggests an order for trying them.

### Can I keep only the game's own force and add just one effect?

Yes. Load **Game Force Base**: only the game's steering force, with every added effect off. Raise just the effects you want and save the profile under a new name. Leave **Game Force Only** unticked: that checkbox keeps every effect off, which is for comparing, not for adding effects.

To keep the game's feel and only soften the kerbs, load **Game Force Base** and raise **Kerb Softening**. If the force then feels too weak or too strong, use **Master Gain**.

### How do I share a profile, or use someone else's?

Use **Export** and **Import** in the profile bar (if you see no buttons there, click the arrow in front of **Profile**). Profiles are small `.toml` files and keep their balance on any wheel; the app tells you which wheel a profile was made on. After importing a profile made on a much stronger or weaker wheel, adjust **Master Gain**.

### A profile from a video or another driver feels dead, too strong or shaky

1. Check that **Wheelbase Max Torque** is your own wheel's value, not the other driver's.
2. Adjust **Master Gain**: what suits a strong wheel can feel empty on a weak one, and the other way round.
3. If it still feels wrong, load a built-in profile and compare. A profile made with a much older version of the app can feel different today, and wheels differ too.

### An older video or guide says something else

Follow this guide and the [README](../../README.md). The app has changed a lot, and settings have been renamed to be clearer. The advice most often out of date is to turn LMU's force feedback off, or to set its Strength to 0 % or 100 %: with the default **Shaft Torque** source it makes no difference ([details](#which-in-game-ffb-settings-should-i-use-in-lmu)). A built-in profile named in an older video may no longer exist: choose one of [today's built-ins](#which-profile-should-i-start-with).

### How do I update without losing my settings?

See [Updating to a new version](../../README.md#updating-to-a-new-version-without-losing-your-settings) in the README: copy the **settings-v2** folder next to the new FFBHUB.exe, or extract the new version over the old one.

### My profile feels different after an update

1. Check that the profile you used before is still selected.
2. Check that **Wheelbase Max Torque** (General tab) is still the maximum your wheel really gives. Some versions ask for it again after an update.
3. If only some cars feel stronger or weaker, use **Car Steering Strength** for those cars: updates can improve how evenly strong the cars feel.
4. If the steering feels lighter since an update from 0.8.255 or an older version, and you use the **In-Game FFB** source (Front Axle tab): the older version could make it heavier than your settings asked for. Raise **Master Gain** until the weight feels right again.
5. Compare with a built-in profile, for example **e-Sports (smooth)**. A profile made for a much older version can feel different today.

If it still feels different, please tell us: the version you had before, the new one, your wheel and the car, with a [log](#how-do-i-record-a-log-to-report-a-problem) if you can.

### How do I record a log to report a problem?

1. Start recording with the record button in the app, or with a wheel button: bind it to **Start / Stop Logging** (Button Bindings tab).
2. Drive for 2 to 10 minutes. Include what you want to improve or fix.
3. Stop the recording.
4. Zip the new files in the `logs` folder next to FFBHUB.exe. A screenshot of your wheel software's settings helps too.
5. Upload the zip to Google Drive, OneDrive or Dropbox, and let anyone with the link open it.
6. Paste the link into our [contact form](https://www.ffbhubsim.com/contact.html). Tell us your game, wheel and app version, the car, the track, and what you felt.

You can also send the log on [Discord](https://discord.gg/r52NvJJgjp) or in a [GitHub issue](https://github.com/coasting-nc/LMUFFB/issues). The [README](../../README.md#recording-a-log-to-report-a-problem) shows the steps with pictures.

### How long should a log be?

Two to ten minutes is usually enough, as long as the recording includes the problem you want to report (for example a few laps where it happens). That is also enough to suggest settings for your wheel and car. Longer recordings, up to a full race, are welcome too, and logs from any car or class help.

A long **RaceRoom** drive is saved in several files, with `_part02`, `_part03` and so on at the end of the name. Please send all of them. **Export diagnostic bundle** puts them in one folder for you.

A log grows by about 15 MB per minute of driving, so 10 minutes is about 150 MB and 30 minutes almost half a gigabyte. While nobody drives, a RaceRoom log hardly grows. GitHub accepts files up to 25 MB, so for anything longer than a minute or two, zip the log (or the whole `logs` folder) and share a link from a file-sharing site (for example Google Drive, OneDrive or Dropbox). Tell us the car, track, wheel and profile, and what you felt.

### The cues feel faint, or I had to raise many effects a lot

Check your wheel's own software first. Its overall strength, equalizer, inertia, damping, friction and smoothing settings act on everything the app sends. A low strength there together with a low **Master Gain** cuts the strength twice (a low wheel-software strength can be a deliberate safety cap, so raise **Master Gain** first if you want to keep it), and an equalizer with its higher sliders turned down, or high inertia, softens the app's vibrations and kicks. The built-in profiles are made for wheel software that is close to neutral. See [your wheel's own software](FFB%20Tuning%20Recommendations.md#your-wheels-own-software-pit-house-fanatec-simucube-simagic-g-hub-and-others) for what to try, including the MOZA Pit House settings. If you prefer to keep your wheel software's settings, raising the app's cues is fine: that is what the sliders are for.

## RaceRoom

### Which in-game settings should I use in RaceRoom?

Keep the ones you have, and set the app's **Steer Torque Source** (Front Axle tab) to **Steering Rack** (recommended). RaceRoom's FFB settings then do not change what you feel, and you do not need to turn its force feedback off. If two forces seem to fight, see [this answer](#the-wheel-feels-like-two-forces-are-fighting). For the strength, use **Steering Rack Gain** and **Master Gain** instead. **Game FFB** follows RaceRoom's own FFB settings.

### The centre feels vague with Steering Rack

First compare the two sources at the same level: set **Steering Rack Gain** and **Game FFB Gain** (Front Axle tab) to the same value. With RaceRoom's FFB Strength at 0 % they then feel the same.

With RaceRoom's force feedback on, **Game FFB** can hold more weight around the centre, depending on RaceRoom's Minimum Force. It can also feel more jumpy on straights. Both sources are fine to use, so keep the one you prefer. If the wheel then feels wrong or too heavy, RaceRoom may be driving it as well: see [two forces fighting](#the-wheel-feels-like-two-forces-are-fighting).

### What is different from LMU?

- **Profiles:** RaceRoom has its own built-ins; new installs start on **Pure Steering (DD Default)**. Values do not carry over from LMU, so start from a RaceRoom built-in. We are still improving them.
- **Strength:** use **Master Gain** and the steering gains. Steering Scale, Strength Margin and Car Strength are LMU-only and hidden.
- **The Easy view** shows RaceRoom's own sliders once its profile is loaded: **Steering Smoothing**, **Cornering Cues**, **Rear Step-out Cue**, **Kick Strength**, Brake Feel, lock-up, ABS and TC pulses, road and engine feel.
- **Cars differ:** RaceRoom has no per-car strength yet. With the same settings, turn-in weight was fine in the Tatuus F4, a bit heavy in a BMW GT3 and very heavy in an Audi GT3. A profile per class helps.
- **Tuning order and built-ins:** see [RaceRoom in the tuning guide](FFB%20Tuning%20Recommendations.md#raceroom) for which built-in to try and a short tuning order.
- **The same ideas apply:** Brake Feel and cornering weight add up at turn-in, the kicks warn of the rear stepping out, and so on. The LMU answers above tell you which kind of control to try.

## If nothing here helps

1. Go back to your saved copy, or to **e-Sports (smooth)**.
2. If the problem remains on a built-in profile, record a log: start recording in the app, drive for 2 to 10 minutes with the problem in it, and stop. [All the steps](#how-do-i-record-a-log-to-report-a-problem).
3. Send it to us and ask for help. The best ways, in this order:
   - our [contact form](https://www.ffbhubsim.com/contact.html);
   - [Discord](https://discord.gg/r52NvJJgjp);
   - a [GitHub issue](https://github.com/coasting-nc/LMUFFB/issues);
   - the [LMU forum thread](https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/): we read it, but rarely answer there.
