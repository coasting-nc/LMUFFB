# Guide to every FFB-HUB effect and how to tune it

> Updated December 2026 (FFB-HUB 0.8.401). Written for Le Mans Ultimate (LMU); [RaceRoom](#raceroom-only-controls) has its own section. Every control in the app also has a tooltip: hover over it.

> **Your safety:** a force feedback wheel can move suddenly and hurt you. Read [your safety](../../README.md#your-safety) first. This guide describes options and what they cost; what you try is your decision.

**Use this guide to look up a control.** It lists every control in the order of the app's tabs: what you feel, which way to move it, and what to watch out for. New here, or not sure what to change first? Start with the [tuning guide](FFB%20Tuning%20Recommendations.md). If you know what you want to fix but not which control to use, start with the [troubleshooting questions and answers](ffb_troubleshooting_guide.md).

**Tip:** you can paste the link to this page and the link to the [troubleshooting guide](ffb_troubleshooting_guide.md) into an AI chat assistant. Describe what you feel and ask it which controls to change; ask it to answer from these two pages only.

## Contents

- [How the effects fit together](#how-the-effects-fit-together)
- [Try one effect at a time](#try-one-effect-at-a-time)
- [The Easy view](#the-easy-view)
- [General tab](#general-tab): strength, wheel, damping, centre
- [Quick Access tab](#quick-access-tab)
- [Front Axle tab](#front-axle-tab): steering source, smoothing, kerbs, understeer
- [Cornering and Rear Axle tab](#cornering-and-rear-axle-tab): corner weight, slide cues, kicks
- [Power Oversteer tab](#power-oversteer-tab)
- [Grip tab](#grip-tab)
- [Braking tab](#braking-tab): Brake Feel, lock-up, Braking Kick, ABS
- [Vibrations tab](#vibrations-tab): road, slide, wheelspin, engine, gear shift
- [Advanced tab](#advanced-tab)
- [Safety tab](#safety-tab)
- [RaceRoom-only controls](#raceroom-only-controls)

## How the effects fit together

What you feel is made of four layers:

1. **The car's steering force**, from the game. This is the base of every profile: weight, self-centring, the road.
2. **Weight cues** added on top: weight that builds in corners (Cornering Feel, Cornering Weight, Direction Change Weight), under braking (Brake Feel), and lightening when the front runs out of grip (Understeer Effect).
3. **Slide cues and kicks**: short pushes and pulls toward counter-steer when the rear starts to step out (Rotation Kick, Braking Kick, Power Kick, SoP Self-Aligning Torque).
4. **Vibrations**: lock-up, ABS, wheelspin, road and slide textures, engine and gear shifts.

Three rules of thumb:
- **One very strong effect hides the others.** Several small changes usually beat one big one.
- **Everything adds up.** If the strongest corners hit your wheel's limit, detail disappears. Lower **Master Gain** so every cue keeps room.
- **Smoothing costs time.** Every smoothing control shows the delay it adds. Keep smoothing as low as you can enjoy.

## Try one effect at a time

To learn what an effect feels like, load **Game Force Base**, raise only that effect, and provoke the situation on purpose. Use a private practice session on a track with wide run-off areas, such as Paul Ricard. Start with a low wheel strength and keep your thumbs off the spokes.

| To feel | Raise | Do this | What you should notice |
| --- | --- | --- | --- |
| The front running out of grip | **Understeer Effect** | In a medium corner, keep turning past the point where the car follows | The steering gets lighter. Unwind a little and the weight comes back |
| The rear sliding | **SoP Self-Aligning Torque** | Traction control off, full throttle in a slow 2nd-gear corner | The wheel pulls toward counter-steer |
| The rear starting to rotate | **Rotation Kick** | On a wide run-off area, steer one way and quickly back the other way | A short push as the rear steps out, none in a steady corner |
| Tyres scrubbing | **Slide Rumble** | At 80–100 km/h on a run-off area, turn the wheel quickly and hold it | A rumble while the tyres slide, none in normal cornering |
| Locked wheels | **Lockup Vibration** | ABS off, brake fully from high speed | A strong vibration until you release the brake a little |
| Wheelspin | **Spin Vibration** | Traction control off, full throttle in 1st gear | A hum that rises as the wheels spin up |
| ABS working | **ABS Pulse** | ABS on, brake fully | A quick pulse. None in cars without ABS |

**When things happen together:**
- **Braking into a corner:** the steering gets heavier as the front loads up. If it suddenly goes light, you asked too much of the front tyres.
- **Power slide:** the wheel pulls toward counter-steer while the wheelspin hum plays.
- **The rear grips again:** the pull changes direction quickly. Straighten the wheel at once.

Then load your usual profile again.

## The Easy view

The **Easy** view (**Easy** and **Advanced**, at the top left; when the window is narrow or the profile row is folded, the buttons show one slider for Easy and three for Advanced) shows the essential settings on one page. A few sliders each move several related settings in the Advanced view, keeping the profile's balance. Switching views never changes a setting.

**Panels fold.** Click the name of a panel, in either view, to fold or open it. A folded panel shows its most important values, and its settings keep working. In the Easy view, **Strength** and **Steering** start folded; Strength still shows the **Master Gain** slider. A panel opens by itself when something in it needs a look. The buttons beside the profile fold too, with the arrow in front of **Profile**; the **Profile** menu has them as well.

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Invert FFB Signal** | Fixes a wheel that pushes away from centre | On by default. Change it only if the force goes the wrong way, with the strength low and your hands clear. LMU's own invert setting does not matter for FFB-HUB |
| **Wheelbase Max Torque** | Nothing directly: tells the app your wheel's strength | Set it to the maximum your wheel really gives |
| **Master Gain** | Everything stronger or weaker | Your main strength control. See [strong and weak wheels](ffb_troubleshooting_guide.md#strength) |
| **Steering Shaft Gain** (or **In-Game FFB Gain**) | The game's steering force compared with the added effects | Raise for more of the car's own feel, lower to let the effects stand out |
| **Car Steering Strength** | This car only, lighter or heavier | 100 % to start with; higher makes this car heavier. Remembered per car |
| **Steering Smoothness** | Left: every road detail, quickest. Right: calmer road grain, then softer kerbs and a softer ABS shake, a little later | Move right if the road feels grainy or kerbs harsh |
| **Understeer Effect** | The steering goes light as the front tyres run out of grip | Raise for a clearer warning; lower if it feels like understeer that is not there |
| **Game Force Only** | Only the game's own force, every effect off | For comparing. Leave it off to use the profile |
| **Cornering Cues** | Weight at turn-in first, then weight that grows with cornering load | Raise for a heavier, more informative corner; lower if it feels heavy or shakes on fast straights |
| **Rear Step-out Cue** | How strongly the wheel tells you the rear is stepping out | Raise to feel slides earlier; lower if the wheel starts to shake |
| **Kerb Calming** | Mutes the rear counter-steering cue on kerbs | Raise if kerbs pull the wheel sideways |
| **Brake Feel** | Heavier steering under braking, lighter under power | Raise for more braking weight; lower if turn-in feels heavy |
| **Lockup Vibration**, **Lockup Strength** | A vibration as the tyres reach and pass the braking limit | Lower if braking feels too busy |
| **ABS Pulse** | The app's own ABS pulse, only while the car's ABS works | Off in most built-ins. To soften the game's own ABS shake, raise Steering Smoothness instead |
| **Kick Strength** | The short kicks when the car starts to rotate: under braking, while turning and under power | 100 % is the built-ins' strength for direct-drive wheels. Lower on weak wheels if kicks feel harsh, or if the wheel shakes |
| **Global Vibrations Strength** | Road, slide, wheelspin and bottoming vibrations together | Lower if vibrations cover the steering |
| **Engine Vibration**, **Gear Shift** | Engine hum and gear-shift knocks, for immersion | Off by default; turn on and set their strength to taste |

## General tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **FFB Device** | — | Your wheel. Not a pedal set or button box |
| **Invert FFB Signal** | Force direction | See the Easy view |
| **Wheelbase Max Torque** | — | The maximum your wheel really gives; less than its rating if you lowered the strength in its own software. Do not raise it for headroom: use **Strength Margin**. A wrong value changes the damping, and with some older or shared profiles the steering too |
| **Minimum Vibration Strength** | Keeps vibrations noticeable on weak wheels or low strength | Start at 0; raise if vibrations feel too faint. Belongs to your wheel, not the profile |
| **Master Gain** | Everything | Main strength control |
| **Steering Scale** | Steering, car-motion cues and vibrations of this profile together; damping stays as it is | 100 % matches your wheel's torque. For more vibration compared with the steering, raise Global Vibrations Strength |
| **Strength Margin** | Steering, cues and vibrations lower, damping unchanged | Use it to make damping relatively stronger, or for headroom. Most built-in profiles use 0 % |
| **Min Force** | Very small forces near centre made stronger | Only for wheels with a real dead zone (some belt and gear wheels). 0 on direct-drive wheels |
| **Stationary Damping** | Resistance when stopped or slow; fades with speed | Raise if the wheel shakes or flops in the pits |
| **Smart Hands-off Protection (Preview)** | Meant to steady the wheel when it swings back and forth by itself at speed | Leave at 0. It does not always stop the swing, and it can resist quick corrections a little. Try **Shake Guard** instead |
| **Hands-off Smoothing** | How calmly hands-off protection reacts | Leave at the recommended 15 ms |
| **Shake Guard**, **Guard Strength** | Calms Cornering Feel and the rear cues only while the wheel shakes by itself | Turn on if the wheel oscillates on fast straights or corner exits. Off by default |
| **Center Feel**, **Fade**, **Center Feel Smoothing** | A little weight around centre, fading after a few degrees | Off in every built-in. Try LMU's 400 Hz first, then add a little if the centre still feels vague |
| **Steering lock from the game** | Correct steering lock | Leave on |
| **Force Meter** | Shows how often the force reaches your wheel's limit | View > Force Meter keeps it on screen. Many hits mean lower Master Gain |

## Quick Access tab

Shortcuts to the settings people change most (Brake Feel, Understeer Effect, SoP Self-Aligning Torque, Rotation Kick, Braking Kick, Car Steering Strength), plus **Recently Introduced Settings**: new controls from recent versions, so you can find and try them quickly. Every slider here is the same setting as on its own tab.

**Detail Boost** (Cornering Weight, Cornering Feel, Rear Align) makes light and medium corners feel stronger while the hardest corners stay close to their usual force. 1.00× is off. High values also make quick direction changes and kerbs stronger.

## Front Axle tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Steer Torque Source** | Where the steering force comes from | **Shaft Torque** (default): the car's own steering force; LMU's FFB settings do not change it. **In-Game FFB**: LMU's own force feedback, after LMU's Strength, Sensitivity, Minimum Steering Torque and Smoothing. Both are equally detailed and quick, apart from LMU's Smoothing |
| **Steering Shaft Gain** / **In-Game FFB Gain** | The game's steering force | Raise for more of the car's own feel |
| **Car Strength** | The steering strength for the car | Only with Shaft Torque and Self-adjusting Strength off. Usually leave the built-in value |
| **Car Steering Strength** | This car only | 100 % to start with; higher is heavier. Remembered per car, for every profile |
| **Keep Game Steering Weight** | The game's steering weight stays as it is | Ticked, Understeer Effect, Brake Feel and Dip Compression Feel no longer change it |
| **Game Force Only** | Only the game's force | For comparing |
| **Steering Smoothing** | Smoother steering force, a little later | Keep low. A few ms softens a grainy feel or the game's ABS shake |
| **Steering Force Response** | How quickly the steering force reaches the wheel | **Direct**: quickest and grainiest. **Responsive**: softer road and kerbs with almost no delay. **Smooth**: softest, about 5 ms later at LMU 400 Hz (7.5 ms at 100 Hz) |
| **Kerb Softening (Preview)** | Softens sharp jolts on kerbs, verges and grass; the road is unchanged | Start at 100 % if kerbs feel harsh; lower if they feel too muted |
| **Grain Smoothing (Preview)** | Calms the fine grain on normal road; kerbs, grass and gravel keep full strength | Raise if the road feels grainy, mostly at 400 Hz. The delay is shown |
| **Understeer Effect** | Steering lightens as the front runs out of grip. LMU's own steering already does this; the effect mostly makes it deeper and clearer, not earlier | Raise for a clearer warning; lower if it lightens when there is no understeer, or if the wheel feels almost empty in a front slide |
| **Understeer Mode** | Legacy, or **Progressive Understeer (Preview)**: lightening that builds as you approach the limit | Try both |
| **Understeer Curve** | When the lightening comes | Below 1.0 lightens early and gently; above 1.0 later, with more margin |
| **Onset Timing**, **Response Delay** | Earlier or later start, quicker or smoother build | Small steps. Lower Response Delay feels crisper |
| **Adapt to Each Car (Preview)** | Fine-tunes the lightening point for each car after a few corners at the limit | Optional |
| **Understeer Scrub (Preview)** | A scrubbing texture when the front slides well past its limit | 0 = off |
| **Dip Compression Feel** | Extra weight and a low thud in dips and compressions. In LMU it stays quiet when the car lands after a kerb | Off by default; immersion |

## Cornering and Rear Axle tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Cornering Weight**, **Cornering Weight Curve** | Weight as the car leans into a corner, consistent across car classes | Raise for a steadier sense of how hard you push. High values can reach the wheel's limit on downforce cars |
| **Cornering Feel** | The car's sideways load in the steering | Small amounts are usually enough. Too much can make the wheel oscillate on fast straights and corner exits, or feel muddy |
| **Cornering Feel Smoothing**, **Cornering Feel Range** | Calmer Cornering Feel; how far it keeps building in hard corners | Smoothing adds delay |
| **Direction Change Weight**, **Full Weight Angle** | Weight through quick left-right changes, building gradually off centre | Raise if quick corrections feel empty; raise the angle for a lighter first turn of the wheel |
| **SoP Self-Aligning Torque** (Rear Align) | A pull toward counter-steer as the rear tyres start to slide | Raise so you feel which way to steer. Too much can make the wheel swing on fast corner exits |
| **Rear Align Version** | **Legacy** (default): warns a little earlier. **New (Preview)**: pulls as soon as the rear steps out and grows with the slide; steady corners feel lighter | Try both |
| **Slide Pull** | New (Preview) only: how strongly a slide pulls | 1.00× as designed |
| **Kerb Calming** | Mutes the rear cue on kerbs | Raise if kerbs pull the wheel left and right |
| **Cornering Feel Boost (Slide)** | Extra weight during a slide, a sense of its size | Very high values feel unnatural |
| **Rotation Kick** | A short push as the rear starts to rotate: the earliest slide cue. Also steadies the wheel on corner exits | Lower if kerbs, bumps or fast straights feel harsh or shaky |
| **Activation Threshold**, **Kick Response** | How sharply the car must rotate to trigger it; how sharp the kick is | Raise the threshold if bumps or high speed set it off |
| **Grip Smoothing** | Calmer grip feel, without delaying a sudden loss | Recommended 30–60 ms |

## Power Oversteer tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Power Kick: Gain** | A kick toward counter-steer when the rear snaps under throttle | Raise to catch power slides earlier. Lower on cars you drive sideways on purpose |
| **Threshold**, **TC Slip Target** | How early it reacts | Lower values react earlier |
| **Curve**, **Snap** | How it builds; an extra push at the start | Snap 0 for a softer kick |

## Grip tab

These settings change how several effects judge grip at once. **Leave them at the built-in values unless you know why you are changing them.**

The first four settings show only while something uses them: **Understeer Effect** above 0 in **Legacy** mode, or **Cornering Feel Boost (Slide)** above 0. Otherwise the tab shows a short note instead, and your values are kept. With the default profile they are hidden.

| Control | What you feel |
| --- | --- |
| **Enable Load-aware Grip** | Grip that depends on each tyre's load. More realistic, can feel grainy on some direct-drive wheels |
| **Grip Signal Smoothing** | Calmer grip feel over bumps and kerbs, for Understeer Effect and the rear cue |
| **Cornering Grip Peak** | How far the car corners before the steering lightens. Raise it if the wheel feels too light at the limit |
| **Braking Grip Peak** | The braking or power slip with the most grip |
| **Enable Grip Limit Detection** and its sliders | Lets the app find the grip limit by itself as tyres and track change. While on, the two Grip Peak settings are not used |

## Braking tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Brake Feel** | Heavier steering under braking, lighter under power | Raise for a clearer sense of braking load. Lower if turn-in feels heavy: it adds up with Cornering Feel as you release the brake |
| **Do not lighten FFB under power** | Brake Feel only adds weight | Tick if the wheel feels light when accelerating out |
| **Even Brake Feel across car classes** | Braking weight about equally strong in every class | On in the built-ins that use Brake Feel |
| **Brake Feel Smoothing**, **Onset**, **Curve** | Smoother, later or differently shaped braking weight | 0 for the earliest cue |
| **Lockup Vibration**, **Lockup Strength** | A vibration as the tyres reach and pass the braking limit | Lower if braking feels busy. Global Vibrations Strength does not change it |
| **Lock-up Mode** | Legacy, or **Progressive Lock-up Cues (Preview)** | Try both |
| **Feedback Style** | **Warning Only**: quiet until you over-brake. **Threshold + Warning**: calm at peak braking, stronger past it. **Full Progressive**: also a subtle build-up before the limit | Pick the one that helps you brake at the limit |
| **Approach**, **At-the-Limit**, **Over-Braking**, **Lock-Up Alarm Balance** | The strength of each stage | Lower a stage you find too busy |
| **Lock-up Slip (start – full)** | When the warning starts and when it is at full strength | Move the markers right for later warnings |
| **Warning Timing** | Earlier or later warnings | Small steps |
| **Texture Feel / Tone** (Progressive), **Vibration Pitch** (Legacy) | Deeper thud or finer buzz | Match your wheel: see [vibration pitch](#vibration-pitch) |
| **Rear Lock-up Emphasis** / **Rear Boost** | Rear lock-ups stronger than front | Lower if rear locks feel too strong |
| **Front Wheel Lightening** | Lighter steering when the fronts lock while turning | Optional |
| **Lock-Onset Kick** | A crisp pulse as a wheel starts to lock | Optional |
| **Kerb Calming** (lock-up) | Bumps and kerbs do not set off the light warning | Raise if kerbs trigger it |
| **Brake Load Cap** | Lets the lock-up vibration grow under heavy braking load | 1.0 = the same at any load |
| **Braking Kick: Gain** | A kick toward counter-steer when the rear goes light under braking or lift-off | Raise to catch entry slides. Keep **Threshold** and **Unload Sens.** at 1.0: a low threshold with a high sensitivity can make the wheel wobble |
| **ABS Pulse**, **Pulse Gain**, **Pulse Frequency** | The app's own ABS vibration while the car's ABS works. Silent on cars without ABS | Off by default |

## Vibrations tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Global Vibrations Strength** | Road, slide, wheelspin and bottoming together | Lower if vibrations cover the steering |
| **Vibration Load Limit** | Stops Road Details and Slide Rumble getting violent under downforce | Lower if they shake hard at high speed |
| **Enable Self-adjusting Tyre Feel** | Road, slide and lock-up vibrations equally strong on every car | Leave on |
| **Slide Rumble**, **Gain**, **Damping**, **Pitch** | A rumble as the tyres slide or scrub | Raise to feel slides as texture |
| **Road Details**, **Road Gain**, **Road Smoothing** | Road cracks and bumps | About half strength gives a sense of the road; full can feel grainy |
| **Spin Vibration**, **Spin Strength**, **Spin Pitch** | A hum as the driven wheels spin | Turn off if it annoys you |
| **Wheelspin Force Reduction** | Lighter steering during wheelspin | 0 % (off) recommended: it can hide information while you catch a slide |
| **Engine Vibration**, **Strength**, **Pitch**, **Rev Limiter Kick**, **Load Feel**, **Style**, **Hum When Standing Still** | The engine through the wheel | Immersion only; off by default |
| **Gear Shift**, **Strength**, **Style**, **Downshift Feel**, **Click When Standing Still** | A knock when shifting | Immersion only; off by default |
| **Bottoming Effect**, **Strength**, **Style** | Scrapes or hits when the car bottoms out | Turn off if the hits are too strong |

### Vibration pitch

Pitch is how fast a vibration shakes the wheel; strength is how hard. A low pitch feels like a deep thud or rumble, a high pitch like a fine buzz. Every wheel passes on some pitches better than others, so there is no single right value.

| Vibration | Control | What happens by itself |
| --- | --- | --- |
| Lock-up | **Texture Feel / Tone**, or **Vibration Pitch** in Legacy mode (Braking tab) | Rear lock-ups have a lower pitch than front ones, so you can tell them apart. In Legacy mode the pitch also rises with your speed |
| ABS | **Pulse Frequency** (Braking tab) | Nothing: it stays where you set it, at any speed |
| Wheelspin | **Spin Pitch** | Rises as the wheels spin faster |
| Slide | **Slide Pitch** | Rises as the tyres slide faster |
| Engine | **Engine Pitch** | Follows the engine speed |

- **It feels buzzy, harsh or tiring:** lower the pitch. Belt and gear wheels often feel better with a lower pitch.
- **It feels vague or slow:** raise the pitch. Direct-drive wheels reproduce a high pitch more clearly.
- **You can hardly feel it:** raise that vibration's strength first, then try another pitch.
- **Two vibrations feel the same:** give one a lower pitch and the other a higher one.

Change one pitch at a time, in small steps, and save the profile. Profiles keep their pitch settings.

## Advanced tab

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Force Response** | How quickly every force reaches the wheel | **Instant**: the quickest, with the most detail; the built-in driving profiles use it. **Direct**: no added delay, as in earlier versions; try it if Instant feels harsh on kerbs or your wheel has problems. The two differ only with LMU at 400 Hz. **Responsive**: about 2.5 ms later, smoother. **Smooth**: about 6 ms later, softest |
| **Texture Response** | How quickly the vibrations follow the car | Responsive recommended |
| **Car Motion Response** | How quickly Cornering Feel, Cornering Weight and Brake Feel follow the car | **Direct** (default) is quickest; the smoother choices are calmer and later |
| **Speed (mute – full)** | Vibrations muted at very low speed | Leave as is |
| **Window Troubleshooting** | How the window redraws | Only if other programs' overlays flicker. Your forces are not affected |

## Safety tab

These soften some sudden jolts, for example when the game stutters. They cannot stop every sudden force, so keep to [the safety advice](../../README.md#your-safety) with them on too. **Leave them at the recommended values** unless you are asked to change them in a report.

| Control | What it does |
| --- | --- |
| **Safety Duration**, **Gain Reduction**, **Safety Smoothing**, **Recovery Ramp Time** | How long and how strongly the force is softened after a jolt or a crash. **Recovery Ramp Time** only sets how gently the force comes back around a crash; on kerbs it changes nothing |
| **Safety on Stuttering**, **Stutter Threshold** | Softens the force when the game stutters |
| **Jolt Guard**, **Instant Jolt Guard** | How abrupt a jolt must be before the force is softened |

## RaceRoom-only controls

RaceRoom has its own built-in profiles (new installs start on **Pure Steering (DD Default)**); we are still improving them. Values do not carry over from LMU. Most effects have the same names and feel the same way; these differ:

| Control | What you feel | How to tune |
| --- | --- | --- |
| **Steer Torque Source** | **Steering Rack** (recommended): the car's own steering force; RaceRoom's FFB settings do not change it. **Game FFB**: RaceRoom's own force feedback, which follows its settings | Keep Steering Rack, unless you want RaceRoom's own feel |
| **Master Gain**, **Steering Rack Gain**, **Game FFB Gain** | Strength | Steering Scale, Strength Margin and Car Strength are LMU-only |
| **Steering Smoothing** | Smooths a grainy feel in RaceRoom's force | Off keeps it raw; the delay is shown |
| **Understeer Smoothing**, **Understeer Release** | Smoother lightening as grip goes and as it returns | Lower is quicker |
| **Cornering Cues** (Easy) | Weight that follows cornering and tyre load | 100 % is the strongest built-in for direct-drive wheels |
| **Rear Step-out Cue** (Easy) | The rear starting to slide, also early under power | As above |
| **Kick Strength** (Easy) | The kicks while turning, under braking and under power | As above |
| **Slide Onset Kick** | A kick toward counter-steer as the car starts to slide while coasting | |
| **Power Slide Early Cue** | An early push when power breaks the rear loose in a corner | |
| **Power Kick**, **Braking Kick** | Kicks under power and under braking | |
| **TC Pulse** | A vibration while traction control cuts power | A low setting is enough |
| **Stationary Damping** | Resistance when stopped | |
