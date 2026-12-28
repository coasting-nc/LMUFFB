# Steering Scale

> **Your safety:** a force feedback wheel can move suddenly and hurt you. Read [your safety](../../README.md#your-safety) first. This guide describes options and what they cost; what you try is your decision.

Steering Scale sets how strong the steering, the car-motion cues and the vibrations of a profile feel together. Damping stays as it is. The value is a **percentage** of your wheel's maximum torque: 100% matches it. The app also shows the same value in Nm below the slider (Effective scale). Your saved profiles and button bindings keep working.

Use **Master Gain** to make everything stronger or weaker. Set **Wheelbase Max Torque** to the maximum your wheel really gives; do not raise it to weaken the force.

## What it changes

Steering Scale changes the steering itself and the car-motion cues: Cornering Feel, Cornering Weight, the rear counter-steering cue (SoP Self-Aligning Torque), the kicks and Scrub Drag. It changes the road, slide, spin, bottoming, ABS and lock-up vibrations by the same share. It does not change the damping, and vibrations never fall below your **Minimum Vibration Strength**. Master Gain scales everything together, damping included.

**Strength Margin** lowers steering, car-motion cues and vibrations together, while damping stays where it is. Most built-in profiles use **0%**. Raise it to make damping stronger compared with the other forces; it is not the same as lowering Master Gain.

## With the In-Game FFB source

The game's own steering force cannot be raised beyond the game's strength before Master Gain. Where that cap is reached depends on Steering Scale, In-Game Gain and Strength Margin. For example, with a 12 Nm wheel, In-Game Gain 100% and Strength Margin 0%, a Steering Scale of 100% (12 Nm) reaches the cap. With Strength Margin 100%, a Steering Scale of 100%, 150% and 200% gives 50%, 75% and 100% of the game's strength.

Past the cap, raising Steering Scale strengthens only the car-motion cues and the vibrations; the steering itself does not get heavier. Added effects, Min Force and the final mix can still raise the force or clip.

With this source, LMU's own settings shape the force, as they do without the app: use LMU's Strength 100% for its plain force, and set the overall strength in the app. At LMU Strength 0% this source has no steering force from the game; the Shaft Torque source does not depend on LMU's settings.

## With the Shaft Torque source

The cap above does not apply. Steering Scale, Steering Shaft Gain and Car Strength set the steering level, and high settings can clip. After changing source, compare the same car and corners and raise Master Gain gradually.

## Practical adjustments

| What you want | First adjustment |
| --- | --- |
| Less force everywhere | Lower Master Gain |
| Lighter steering, same cues and vibrations | Lower Steering Shaft Gain (In-Game FFB Gain with the In-Game FFB source) |
| Lighter steering, cues and vibrations in one profile, same damping | Lower Steering Scale |
| Stronger or weaker vibrations only | Global Vibrations Strength; ABS and lock-up have their own strengths |
| More damping compared with steering, cues and vibrations | Raise Strength Margin and check the balance |
| More of one slide or braking cue | Raise that effect, rather than Steering Scale past the cap |
| More detail at the peaks | Check for clipping and lower the strongest settings; a clipped force cannot get its peaks back |

Save a copy of your profile before tuning. Change one setting at a time, with the same wheel settings, car and test corner. RaceRoom does not use this LMU setting.
