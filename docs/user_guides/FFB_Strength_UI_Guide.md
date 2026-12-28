# FFB strength controls

> **Your safety:** a force feedback wheel can move suddenly and hurt you. Read [your safety](../../README.md#your-safety) first. This guide describes options and what they cost; what you try is your decision.

This guide explains the controls that set how strong the force feedback feels in Le Mans Ultimate. For worked examples, see the [Steering Scale guide](Cornering_Steering_Weight_Guide.md).

## The controls, in the order to set them

| Control | Where | What it does |
| --- | --- | --- |
| **Wheelbase Max Torque** | General | The maximum your wheel really gives; less than its specification if you lowered the strength in its own software. Never use it to weaken the force. |
| **Master Gain** | General | Makes everything stronger or weaker: steering, car-motion cues, vibrations and damping. Start low on a direct-drive wheel and raise it gradually. |
| **Steering Scale** | General | How strong this profile's steering, car-motion cues and vibrations feel together. Damping stays as it is. |
| **Strength Margin** | General (Advanced calibration) | Lowers steering, car-motion cues and vibrations together while damping stays the same. Use it to make damping relatively stronger. |
| **Min Force** | General | Lifts the very smallest forces, for wheels with a dead zone around center. Leave it at 0 on direct-drive wheels. |
| **In-Game FFB Gain** | Front Axle | How much of the game's steering force you feel with the In-Game FFB source. |
| **Steering Shaft Gain** | Front Axle | The steering level with the Shaft Torque source. |
| **Car Steering Strength** | Front Axle, Easy view | The steering level of this car only, for every profile. 100 % is the starting strength (in LMU the automatic one, in RaceRoom the strength the game gives the car); higher is heavier. |
| **Car Strength** (older profiles only) | Front Axle | The steering level with the Shaft Torque source. A higher value gives a lighter steering. |
| **Self-adjusting Strength** | Advanced | Lets the app adjust the steering strength by itself during a session, so different cars feel similar. Off by default and not recommended for most drivers. |

## Effect sliders labelled “% of steering”

These sliders use the **Effective scale** in **General → FFB Scaling → Advanced calibration**. For a 12 Nm wheelbase at 75% Steering Scale, the effect reference is 9 Nm. The slider then shows **20% of steering (1.8 Nm ref.)** for an effect set to 20%. The Nm value is a reference for that setting. The force you feel changes as you drive and also depends on Master Gain. A narrow window keeps both numbers and shortens the wording.

## Recommended order

1. Set **Wheelbase Max Torque** to the maximum your wheel really gives (**Tools > Quick Setup: Your Wheel...** helps). With the default Shaft Torque source, LMU's own FFB settings do not change what you feel.
2. Choose the steering source: **Shaft Torque** (the default; LMU's FFB settings do not change it) or **In-Game FFB** (LMU's own force feedback, after LMU's FFB settings).
3. Set **Master Gain** to a comfortable overall strength.
4. Adjust **Global Vibrations Strength** until the vibrations feel right compared with the steering.
5. If the force goes flat at its peaks (clipping), raise **Strength Margin** or lower **Steering Scale**.
6. Only then tune the individual effects (Cornering Feel, Cornering Weight, the kicks, Direction Change Weight).

## Weaker and stronger wheels

The built-in profiles use the same share of your wheel's maximum torque on every wheel. Keep **Wheelbase Max Torque** at the maximum your wheel really gives and set the strength with **Master Gain** only; it scales everything together, so nothing else needs changing.

| Built-in profile | Master Gain as shipped | 5 Nm wheel | 25 Nm wheel |
| --- | ---: | ---: | ---: |
| e-Sports (smooth), its v2 (Preview), Clear Cues All-Round, e-Sports, Immersive | 40 % | 80–100 % | about 28 % |
| Balanced Feel, Pure Cornering | 44 % | 80–100 % | about 31 % |

On a 25 Nm wheel that is about 30 % lower; drivers on strong wheels settled at about 5 Nm at the heaviest steering. On a 5 Nm wheel it is about 2 to 2½ times the shipped value; higher values make the hardest corners go flat at the wheel's limit. Within GT3, switching cars needs no strength change.

## Common problems

| What you feel | Try |
| --- | --- |
| Too heavy everywhere | Lower Master Gain |
| Steering too heavy, vibrations fine | Lower Steering Shaft Gain (In-Game FFB Gain with the In-Game FFB source) |
| Details vanish at peak load | Raise Strength Margin or lower Steering Scale; check the **Force Meter** in the General tab |
| Different weight from car to car | Adjust **Car Steering Strength** (remembered per car). If one car needs a different feel altogether, make a profile for it and choose **Profile > Bind to current car** while you are in it |
| Nothing changes when you raise Steering Scale (In-Game FFB) | You have reached the game's steering cap; only the car-motion cues and vibrations get stronger. Raise In-Game FFB Gain or Master Gain instead |

RaceRoom uses Master Gain and its own steering gains; Steering Scale, Strength Margin and Car Strength do not apply there.
