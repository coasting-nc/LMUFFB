![Coffee](https://cdn.jsdelivr.net/npm/lucide-static@latest/icons/coffee.svg) [Donate to Support this App](https://ffbhub-shop.fourthwall.com)

Official Website (New): https://www.ffbhubsim.com

FFB-HUB Discord: https://discord.gg/r52NvJJgjp

# FFB-HUB (previously called LMUFFB)

A Telemetry-based Force Feedback app for LMU and RaceRoom.

LMUFFB is being renamed **FFB-HUB** as we expand support for additional racing simulators.

![Coffee](https://cdn.jsdelivr.net/npm/lucide-static@latest/icons/coffee.svg) **Support FFB-HUB:** [Make a donation](https://ffbhub-shop.fourthwall.com)

If you find this app useful, consider contributing to support ongoing development, bug fixes, and compatibility with more simulators.

Some of the benefits of this app (with the right settings and a direct drive wheelbase) are:

* Usually clearer FFB than with in-game FFB. Driving cues are easier to feel.
* You can still get some FFB improvements even in lower-end wheels (G29, T300), or DDs at 3-5 Nm
* Brake Feel and Understeer effects in RaceRoom
* Brake Feel effect in LMU
* For LMU, feeling power oversteer slides out of corners earlier, thanks to the Rotation Kick effects
* For LMU, more noticeable detail at comfortable (lower) force levels, while with the game FFB you usually have to make the FFB very strong in order to feel details that remain very subtle.
* FFB-HUB avoids having too strong FFB where it is not needed, and too weak when it is needed. The app gives a nicer, more balanced, more informative FFB experience.
* Some drivers describe the improvement in FFB that you can achieve with this app as much greater than the differences between direct drive wheelbases.
* Adjust FFB strength and any other setting on the fly while driving by binding buttons on your steering wheel or button box.
* Being able to customize the FFB to tailor it to your preferences. Reduce effects you find excessive and emphasize the information you find useful.

For example, in RaceRoom’s GT3 cars at Bathurst, in turn T3/T4 you can feel the load shifts as you go up and down on the track undulations, and you can tell if it is the front or the rear of the car that is washing out.

![FFB-HUB main window, Easy view, with Le Mans Ultimate](docs/screenshots/ffbhub_main_window.png)

## 📥 Download

*   **[Standard Releases (Recommended)](https://github.com/coasting-nc/LMUFFB/releases)**: Stable versions, released less frequently.

## Installation & Configuration 

### Your safety

A force feedback wheel can move suddenly and hard, above all a direct-drive wheel, and can hurt your hands, wrists or arms. No setting in FFB-HUB, in the game or in your wheel's software removes that risk completely.

- **Follow your wheel maker's safety instructions.** Where they differ from our guides, the maker's come first.
- **Start low.** After installing, and before any change that can make the wheel stronger or let it move more freely, lower the strength. Drive slowly first, then raise it step by step, never beyond what you can hold comfortably.
- **Mind your hands.** Keep your thumbs off the spokes. Keep hands, hair, loose clothing and jewellery away from the wheel while the app or the game starts, and whenever you are not driving.
- **Know how to stop the wheel.** Keep its emergency stop, torque-off button or power switch within reach. If the wheel moves in a way you cannot control, let go, keep clear and switch it off. Do not try to catch a wheel that is swinging or spinning by itself.
- **Keep children and pets away,** and explain all this to anyone else who drives.
- **Stop if something hurts** or the wheel behaves in an unexpected way.

Our guides describe options, what they give and what they cost. They cannot know your wheel, your rig or your health, so what you try, and how far you go, is your decision and your responsibility. The licence agreement you accept in the app applies.

### Install and set up

For both LMU and RaceRoom:

1. Extract the zip to a folder where you can write files, such as a folder in Documents or Downloads. Do not use Program Files.
2. Start FFBHUB.exe
3. Select your wheel under FFB Device.
4. Choose LMU or RaceRoom using the Game selector at the top of the app.
5. Run the game in Borderless Mode or VR (you can run the game before or after the app, it does not make any difference). 
6. In RaceRoom, you can keep your usual force feedback settings: with Front Axle tab -> Steer Torque Source on **Steering Rack** (recommended) they do not change what you feel. **Game FFB**, which the T300 Default profile uses, follows RaceRoom's own FFB settings; with RaceRoom's FFB Strength at 0% the two feel the same. If two forces seem to fight, turn RaceRoom's force feedback off.
7. In LMU, you can keep your usual force feedback settings: with the default **Shaft Torque** source (step 8) they do not change what you feel, so you do not need to change them when you switch between the app and LMU's own force feedback. You do not need to turn LMU's force feedback off or set its Strength to 0%; older guides and videos said so, but it is out of date.
    - Optional: if your LMU version has "Use Constant Steering Force Effect", turning it off may avoid a short bump when you leave or enter the car.
    - **If you have a Logitech wheel** and feel no force from FFB-HUB, or a second force, turn off LMU's **Use vendor specific Force Feedback** and **TRUEFORCE**, then **restart LMU**. The restart matters. You can turn them on again when you drive without FFB-HUB.
    - The [troubleshooting guide](docs/user_guides/ffb_troubleshooting_guide.md#which-in-game-ffb-settings-should-i-use-in-lmu) explains what each LMU setting changes with the app.
8. With the default **Shaft Torque** source, LMU's FFB settings do not change what you feel. With Front Axle tab -> **In-Game FFB**, LMU's Strength, Sensitivity, Minimum Steering Torque and Smoothing shape the force, as they do without the app; for LMU's plain force use Strength 100%, Sensitivity 100%, Minimum Steering Torque 0% and Smoothing 0, and set the strength in the app.
9. **Enable LMU's 400 Hz telemetry (recommended).** By default LMU sends its data 100 times per second. With 400 Hz telemetry, FFB-HUB gets each update sooner and the force feels cleaner. To enable it:
    1. Close LMU.
    2. Open the `UserData\player` folder inside LMU's install folder. FFB-HUB's notice has a button that opens it.
    3. Open **Settings.JSON** in a text editor.
    4. Search for **Plugin Mask** (Ctrl+F; the file is long) and set it to **1** (by default it is **4**).
    5. Save the file and start LMU again.

    The status line then shows "Connected to LMU (400 Hz)". While LMU runs at 100 Hz, FFB-HUB shows a notice with these steps; you can dismiss it and reopen it with the yellow button next to the status. LMU keeps this setting when FFB-HUB is closed; to go back to 100 Hz, set **Plugin Mask** to **4** again.
10. Check **Wheelbase Max Torque** (asked at the first start; later under **Tools > Quick Setup: Your Wheel...**), choose a profile (see "Choosing a profile" below) and adjust **Master Gain**. The same window can give wheel buttons to Master Gain and Car Steering Strength (optional).

When not in VR, make sure the game **Display Mode** is **Borderless** (prevents crashes and minimizing, and lets FFB-HUB's on-screen messages appear over the game).


### Where your settings are

- FFB-HUB keeps your settings and profiles in the **settings-v2** folder next to FFBHUB.exe (profiles in `settings-v2/user_presets`). The folder button next to the profile list opens it.
- When you update from an older version, your settings and profiles are converted once, and the original files are kept in `settings-v2/legacy-backup`.
- To use a profile someone shared, use **Import** (any folder works), or copy it into `settings-v2/user_presets`. A profile copied into the old `user_presets` folder is imported at the next start.
- To go back to an older version, run it from its own folder.

### Updating to a new version without losing your settings

To keep both the old and the new version of the app, in separate folders:

1. Extract the new zip to a new folder and close FFB-HUB if it is running.
2. Copy the **settings-v2** folder from the old folder next to the new FFBHUB.exe.
3. If you are coming from a version before 0.8 (no **settings-v2** folder), copy `config.toml`, the `user_presets` folder and, for RaceRoom, the `r3e` folder instead; they are converted at the first start.
4. Start the new FFBHUB.exe.

You can also make an extra backup of your current profile(s) using the **Export** button in the app (in the profile bar at the top), and save them somewhere safe. You can later use the **Import** button to bring them back.

If you no longer need the old version, you can delete its folder once you have a backup of your previous settings and have checked that everything is in the new version.

---

**Alternative option (update "in place"):**

The download contains only the app and its documents, never a `settings-v2` folder, so you can also update "in place": your settings, profiles, car bindings and logs are kept.

To do that:

1. Close FFB-HUB.
2. Make a backup of your existing FFB-HUB folder.
3. Copy the new app version into the existing app folder: Extract the new zip into the folder that holds your current FFBHUB.exe, and choose **Replace the files** when Windows asks.
4. Start FFBHUB.exe. Your settings and profiles are as you left them.



<a name="easy-and-advanced-views-lmu"></a>

### Easy and Advanced views

The window opens in **Easy** when you use a built-in profile: one page with the essential settings, where a few sliders each set several related settings for you. **Advanced** shows every tab and setting. Switch at the top left with **Easy** and **Advanced** (in a narrow window, one slider is Easy, three sliders is Advanced); switching never changes a setting. If a guide names a setting or tab you do not see, click **Advanced**. **Game and Wheel** folds itself to one line once the game is connected and your wheel works, and opens again if something needs a look.

<a name="choosing-a-profile-for-lmu-ffb-hub-0840-and-later"></a>
<a name="choosing-a-profile-lmu"></a>

### Choosing a profile for LMU

| Profile | Effects | Balance |
| --- | --- | --- |
| **e-Sports (smooth)** | • The default, and where new users start<br>• Like **e-Sports**, with **Steering Force Response** on Responsive for a smoother road and **Kerb Softening (Preview)** at 100 % for softer hits on kerbs<br>• A very small cost in quickness against e-Sports | e-Sports' early cues without the grain and the sharp kerb hits. |
| **e-Sports (smooth) v2 (Preview)** | • Like **e-Sports (smooth)**, but lighter in corners, with stronger lock-up vibration and a firmer **Power Kick**<br>• A preview: tell us which of the two you prefer | For drivers who find **e-Sports (smooth)** heavy in corners, or want to notice a lock-up sooner. |
| **Clear Cues All-Round** | • For every car (the default until 0.8.283)<br>• Clear rear and rotation cues from **Cornering Feel**, **SoP Self-Aligning Torque** and the kicks<br>• Clear **Cornering Weight** and **Brake Feel**, light **Direction Change Weight**<br>• A light **Lock-up Vibration** that never covers the steering<br>• Off: **Understeer Effect**, **Center Feel**, ABS and surface vibrations | Clear cues on a calm base, without clipping at 12 Nm. |
| **Pure Cornering** | • The most direct and raw<br>• Strongest **Cornering Feel** and a firm **SoP Self-Aligning Torque**<br>• **Direction Change Weight**, like Clear Cues All-Round<br>• The earliest **Rotation Kick** and strongest **Power Kick** (as in e-Sports)<br>• Off: **Understeer Effect**, **Brake Feel**, **Smart Hands-off Protection (Preview)** and all added vibrations (lock-up, ABS, slide) | What the car does in corners, with nothing added on top. |
| **e-Sports** | • The quickest response: no setting adds delay between the car and your wheel<br>• Built on Clear Cues All-Round, with stronger rear and rotation cues from **SoP Self-Aligning Torque** and the kicks (as strong as in Pure Cornering)<br>• **Steering Force Response** on Direct: the road can feel a little grainier; Responsive smooths it at a very small cost in quickness<br>• Clear **Cornering Weight** and **Brake Feel**, a light **Lock-up Vibration**<br>• Off: **Understeer Effect**, **Center Feel**, ABS and surface vibrations | The earliest cues, for drivers who want every reaction as soon as possible. Set LMU to 400 Hz and keep your wheelbase software's smoothing low. |
| **Immersive** | • **e-Sports (smooth)** with **Engine Vibration** and **Gear Shift** on<br>• The rest as **e-Sports (smooth)** | For drivers who want to feel the engine and the gear changes. Lower **Gear Shift** if the knocks feel too strong. |
| **Balanced Feel** | • The all-round profile<br>• Medium **Cornering Feel** with **Cornering Feel Boost (Slide)**<br>• The strongest **Brake Feel**<br>• A clear **Understeer Effect** and a noticeable **Slide Rumble**<br>• Moderate kicks, light smoothing and some **Kerb Calming**<br>• Off: lock-up and ABS vibrations | Every cue present at a moderate level, a little softer than Pure Cornering. |
| **Clean Steering + Lock-Up** | • The braking profile<br>• **Lock-up Vibration** and **ABS Pulse** both on<br>• Strong **Cornering Feel** (slightly smoothed)<br>• The strongest **SoP Self-Aligning Torque**, **Braking Kick** and **Cornering Weight**<br>• Some **Brake Feel** and a clear **Understeer Effect**<br>• Off: **Power Kick**<br>• Slightly lower Steering Scale and Master Gain than the others | Steering-led, with clear feedback when you brake hard or lock a tyre. |
| **Clean Steering** | • Mostly the car's own steering force<br>• Light **Cornering Feel**, **SoP Self-Aligning Torque**, **Understeer Effect** and **Brake Feel**<br>• A small **Power Kick**<br>• Off: **Braking Kick** and all added vibrations | Clean and steering-led, with few added effects. |
| **Minimalist Steering** | • The calmest<br>• The weakest **Cornering Feel**, **SoP Self-Aligning Torque** and **Understeer Effect**<br>• The strongest **Kerb Calming** and the most smoothing<br>• A light **Slide Rumble** and light **Cornering Weight**<br>• Off: **Brake Feel**<br>• Vibrations a little quieter overall | Smooth and calm, with soft kerbs. |
| **Classic Feel (Shaft Torque)** | • For direct-drive wheels, like early versions of the app<br>• Light steering, so **Cornering Feel** and **SoP Self-Aligning Torque** stand out<br>• Off: **Understeer Effect**, **Brake Feel**, **Cornering Weight** and all added vibrations | Light steering with clear cornering and rear cues. |

Other profiles:
- T300 Default: Thrustmaster T300 and similar belt or gear wheels.

### Strength and vibration settings (LMU)

- **Car Steering Strength** (Front Axle tab): each car starts at a similar strength automatically. If one car feels too heavy or too light, adjust it here, also while driving or with a wheel button; FFB-HUB remembers it for that car on your computer. 100% is the automatic strength; a higher value makes the steering heavier. RaceRoom has it too: there every car starts at 100%, the strength the game gives it.
- **Minimum Vibration Strength** (General tab, Wheelbase Configuration): on weaker wheels, raise it if road, lock-up or other vibrations feel too faint. It belongs to your wheel, not to the profile.

### Weaker and stronger wheels: set the strength with Master Gain (LMU)

The built-in profiles use the same share of your wheel's maximum torque on every wheel, so on a weak wheel they feel light and on a very strong wheel they can feel heavy. Keep **Wheelbase Max Torque** at what your wheel really gives: its maximum torque, or less if you lowered the strength in the wheel's own software. Change only **Master Gain**: Wheelbase Max Torque is not a strength control. Most of the force does not change with it, but the damping does. Master Gain scales the steering, the car cues and the vibrations together, so nothing else needs changing. Starting points:

| Built-in profile | Master Gain as shipped | 5 Nm wheel | 25 Nm wheel |
| --- | ---: | ---: | ---: |
| e-Sports (smooth), its v2 (Preview), Clear Cues All-Round, e-Sports, Immersive | 40 % | 80–100 % | about 28 % |
| Balanced Feel, Pure Cornering | 44 % | 80–100 % | about 31 % |

- **Strong wheels (about 25 Nm):** lower Master Gain by about 30 %. Drivers on strong wheels settled at about 5 Nm at the heaviest steering, where the shipped value gives about 7 Nm.
- **Weak wheels (about 5 Nm):** raise Master Gain step by step, up to 80–100 %, about 2 to 2½ times the shipped value. Going higher adds weight in normal corners but makes the hardest corners go flat at the wheel's limit. Lower **Global Vibrations Strength** only if the vibrations then feel too strong.
- **Switching cars:** within GT3, cars come out at a similar strength, so no change is needed. If one car still feels different, use **Car Steering Strength** for that car.

These are starting points from drivers' logs; adjust to taste.

### Button bindings

- In the **Button Bindings** tab you can bind wheel or controller buttons to Master Gain, other settings, profile switching and **Start / Stop Logging**.
- Bindings work whenever LMU is running (garage, pits, menus or on track), even when FFB-HUB is not the active window. Settings that can only change while parked show a message if you press them while moving.
- **Logging:** with one button bound, it starts and stops logging. Bind a second button if you want separate Start and Stop buttons.
- **On-screen messages** confirm each change. Starting a recording shows a red circle and "STARTED RECORDING"; stopping shows a grey square and "STOPPED RECORDING" with the saved file name. They appear over the game in borderless or windowed mode, not in exclusive fullscreen or VR. You can turn them off with "Show overlay confirmation" in the Button Bindings tab.

## Help us improve the app

1. **Tell us about a problem or ask for advice:** use the [contact form](https://www.ffbhubsim.com/contact.html) on our website, or [Discord](https://discord.gg/r52NvJJgjp). A log helps us most: see below.
2. **Report a bug on GitHub:** [open a GitHub issue](https://github.com/coasting-nc/LMUFFB/issues).
3. **LMU forum:** there is also a [thread for the app](https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/). We read it, but rarely answer there.

### Recording a log to report a problem

Whenever you run into a problem or feel something on the wheel you dislike, recording a log right as it happens helps us see what occurred and fix it quickly.

1. **Bind a wheel button to Start / Stop Logging (recommended):**
   - Open the **Button Bindings** tab and find **Start / Stop Logging**.
   - **Click to assign** in the **Increase / Toggle / On** column and press a button on your wheel (`Esc` cancels).
   - With **one button** bound, it acts as a toggle: press it once while driving to start recording as soon as you feel the issue, and press it a second time to stop.
   - If you want separate buttons instead, bind a second button under **Decrease / Off**.

      <img width="758" height="270" alt="image" src="https://github.com/user-attachments/assets/cd119429-e7d4-4328-8527-27b69bcb3022" />

2. Overlay Confirmation Messages
   - Optional: The app shows overlay messages to confirm when it starts or stops recording a log.
   - They show over the game in Borderless mode. If they do not, check that **Show overlay confirmation** is ticked in **Button Bindings**.

     <img width="560" height="114" alt="image" src="https://github.com/user-attachments/assets/49747892-0cf2-401f-9a74-d54aa361de43" />

     <img width="559" height="114" alt="image" src="https://github.com/user-attachments/assets/75a45c35-f15a-47f0-9c6e-c3368ca690ac" />

3. **Find the log and send it to us:**
   - Logs are saved inside the **`logs`** folder next to `FFBHUB.exe`. If you change car or track while recording, the app starts a new log file.
   - **Keep recordings short:** start recording just before the problem and stop soon after it. A log grows by about 15 MB per minute of driving. Two to ten minutes that include the problem are usually enough; longer recordings, up to a full race, are welcome too.
   - Zip the new files, or the whole **`logs`** folder. Upload the zip to a file-sharing site (for example Google Drive, OneDrive or Dropbox) and let anyone with the link open it.
   - Paste the link into our [contact form](https://www.ffbhubsim.com/contact.html) and describe the problem. You can also send it on [Discord](https://discord.gg/r52NvJJgjp) or in a [GitHub issue](https://github.com/coasting-nc/LMUFFB/issues).
   - GitHub limits single attachments to **25 MB** (under two minutes of driving), so use a link there too.

## Troubleshooting

The **[troubleshooting questions and answers](docs/user_guides/ffb_troubleshooting_guide.md)** cover setup, strength, kerbs, grain, oscillation, braking, slides, vibrations, app messages and RaceRoom. The **[guide to every effect](docs/user_guides/ffb_effects.md)** explains what each control does and how to tune it. Tip: you can paste the links to these two guides into an AI chat assistant, describe what you feel, and ask it which settings to change.

The most common questions:

-   **No force at all:** check that **FFB Device** is your real wheel, that the status line says "Connected to Le Mans Ultimate" (or RaceRoom), and that **Master Gain** and your wheel software's strength are not very low. If the app says "Windows offers no force feedback for this wheel", see [that answer](docs/user_guides/ffb_troubleshooting_guide.md#windows-offers-no-force-feedback-for-this-wheel).
-   **Too weak or too strong:** use **Master Gain** (see "Weaker and stronger wheels" above). If only one car feels different, use that car's **Car Steering Strength**.
-   **The wheel oscillates on straights or jerks on corner exits:** lower **Rotation Kick** and **SoP Self-Aligning Torque** (in the Easy view: **Rear Step-out Cue** and **Kick Strength**), and hold the wheel at speed. If it swings so hard that you cannot control it, let go, keep clear and switch the wheel off.
-   **Kerbs feel too harsh:** try **Kerb Softening (Preview)** (Front Axle tab), or set **Steering Force Response** to **Responsive**. Kerb Softening takes the edge off sharp hits. The longer shaking while you ride a kerb stays; a lower **Master Gain** reduces that, together with everything else. In the Easy view, move **Steering Smoothness** to the right. **Kerb Calming** only calms the rear cue on kerbs.
-   **Too much vibration while braking:** lower **Lockup Strength**. A shake when ABS works comes from the game's own force: move **Steering Smoothness** to the right, or raise **Steering Smoothing** to about 8 ms.
-   **The force goes the wrong way:** lower the strength, keep your hands clear, then change **Invert FFB Signal** in FFB-HUB (in the Easy view, click **Strength** to open that panel). It is on by default. LMU's own invert setting does not matter.
-   **The app cannot set up or save its settings folder:** move the whole FFB-HUB folder out of `C:\Program Files` or a synchronised folder, for example to Documents or Downloads.
-   **Too many options:** use the **Easy** view (top of the window).
-   **Sharing profiles:** use **Export** and **Import** in the profile bar.
-   **Any other issue:** send us a log (see "Recording a log" above) with the [contact form](https://www.ffbhubsim.com/contact.html), on [Discord](https://discord.gg/r52NvJJgjp) or in a [GitHub issue](https://github.com/coasting-nc/LMUFFB/issues).
## FAQ

**Q: Kerbs feel very strong. What can I change?**

**A:** Raise **Kerb Softening (Preview)**, which takes the edge off sharp hits on kerbs. The longer shaking while you ride a kerb stays; a lower **Master Gain** reduces that, together with everything else. The default **e-Sports (smooth)** and **Immersive** already have it at 100 %; most other built-ins have it off. Then look at **Steering Force Response**. Only **e-Sports** uses **Direct**, the quickest and grainiest choice; there, **Responsive** gives softer kerbs with almost no delay. The other built-ins already use Responsive. **Smooth** gives the softest kerbs, but the steering force comes later (about 5 ms with LMU at 400 Hz, 7.5 ms at 100 Hz). The app shows the delay below the setting. See *Kerbs feel too harsh* in the Troubleshooting section.

**Q: RaceRoom: can I keep RaceRoom's own force feedback with the app?**

**A:** Yes. With Front Axle -> Steer Torque Source set to **Steering Rack** (recommended), the steering force you feel is RaceRoom's own steering force for that car, the same force RaceRoom's FFB is built on. RaceRoom's FFB settings (strength, smoothing and so on) do not change it; use the app's **Steering Rack Gain** and **Master Gain** instead. You do not need to turn RaceRoom's force feedback off; do that only if two forces seem to fight. (**Game FFB** is the other choice: it follows RaceRoom's own FFB settings.)

**Q: Can I keep only the game's own force and add just one effect, for example Brake Feel? (LMU and RaceRoom)**

**A:** Yes. Load the built-in profile **Game Force Base**. It has only the game's own steering force, with every added effect and vibration off. Then turn on or raise just the effects you want, for example **Brake Feel** (Braking tab), and save the profile under a new name. Adjust the overall strength with **Master Gain**.

In LMU, leave **Game Force Only** (Front Axle) unticked: that checkbox keeps every effect off even when you raise its slider, which is useful for comparing, not for adding effects.

**Q: Where does the app get its data from the game?**

**A:** From the official data interface that LMU provides for external apps, introduced with LMU 1.2 in December 2025.


## Upcoming Features

* Wet Weather Haptics (Hydro-Grain): vibration cues telling when the tires are on dry or wet surface, and if there is grip or not. This tries to replicate some the particular wet track grip and dynamics that can be felt in real life cars.
* More simulators in the works.
  
## Feedback & Support

For feedback, questions, or support:
*   **[Contact form](https://www.ffbhubsim.com/contact.html)** on our website: the best way to ask for help or send a log.
*   **[Discord](https://discord.gg/r52NvJJgjp)**: questions, settings and discussion.
*   **[GitHub issues](https://github.com/coasting-nc/LMUFFB/issues)**: bugs and feature requests.
*   **[LMU forum thread](https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/)**: we read it, but rarely answer there.

## Licensing & Project Status

As of April 11th 2026, this project has transitioned to a proprietary, closed-source model. 

### Statement on Independent Development and Licensing:
- **Ownership & Originality:** The current codebase is entirely proprietary and owned solely by the author. It has been developed independently from scratch.
- **No Third-Party GPL Code:** This software does not use, fork, incorporate, or depend on code from any other GPL-licensed projects. 
- **Transition from Open-Source:** Prior to April 11th 2026, an early prototype of this project was briefly hosted as open-source under the GPL license. 
- **Purging of Community Contributions:** To ensure complete compliance with open-source licenses, all of the previous minor contributions by external developers (including merged pull requests and community-suggested code snippets) have been entirely discarded and rewritten from scratch using clean-room, independent implementations. No community-contributed code remains in the current codebase.

We take intellectual property rights seriously and have taken exhaustive measures to ensure this software is entirely independent.

## Documentation

Most guides are easier to read [on our website](https://www.ffbhubsim.com/guides.html).

*   [Tuning guide](docs/user_guides/FFB%20Tuning%20Recommendations.md) - **Start here** to find a feel you like: which profile to try, and what to change first
*   [Troubleshooting questions and answers](docs/user_guides/ffb_troubleshooting_guide.md) - What to change for what you feel, setup questions and app messages
*   [Guide to every effect](docs/user_guides/ffb_effects.md) - **Look up** a single control: what it feels like and which way to move it
*   [FFB strength controls](docs/user_guides/FFB_Strength_UI_Guide.md) and the [Steering Scale guide](docs/user_guides/Cornering_Steering_Weight_Guide.md)
*   [Step-by-step guide](docs/user_guides/step_by_step_tuning_guide.md) - Optional: build a profile from zero, for drivers who enjoy tuning

Most guides were written for LMU before RaceRoom support was added; RaceRoom differences are noted where they matter.

##  Videos, Reviews and Tutorials

UKOG: [This FFB App is Blowing Up… But is it Actually Better? (Le Mans Ultimate)](https://www.youtube.com/watch?v=4OVys-06StM)

[![UKOG](https://img.youtube.com/vi/4OVys-06StM/hqdefault.jpg)](https://www.youtube.com/watch?v=4OVys-06StM)

Gamer Muscle: [This FFB App Completely Transforms LMU – Full Setup, Profiles & Download](https://www.youtube.com/watch?v=CQJRmhMaoPU)

[![Gamer Muscle](https://img.youtube.com/vi/CQJRmhMaoPU/hqdefault.jpg)](https://www.youtube.com/watch?v=CQJRmhMaoPU)

For the RaceRoom side of the app: Gamer Muscle: 
[RaceRoom FFB Just Got A HUGE Upgrade! You NEED This App! - FFB-HUB](https://www.youtube.com/watch?v=OprLKlyj4r8)

[![Gamer MuscleRR](https://img.youtube.com/vi/OprLKlyj4r8/hqdefault.jpg)](https://www.youtube.com/watch?v=OprLKlyj4r8)

Dalking: [LMU FFB App Explained in Detail | Settings, Effects & My Setup](https://www.youtube.com/watch?v=qAvCqoPBkys)

[![Dalking](https://img.youtube.com/vi/qAvCqoPBkys/hqdefault.jpg)](https://www.youtube.com/watch?v=qAvCqoPBkys)

[Dalking's video](https://www.youtube.com/watch?v=qAvCqoPBkys) is an excellent step by step guide for setting up the app from scratch for LMU, tuning each effect in the most effective order, and explaining what each effect does.

To find and share FFB-HUB profiles, see:
* Dalking LMUFFB profile, developed for a 18 Nm VNM wheelbase, from his discord: https://discord.gg/xfwJwUa
* UKOG discord, which has a section with user profiles and discussions for specific wheelbases: https://discord.gg/ukog
* Gamer Muscle Patreon (free): from which you can download GM profiles for GT3s, LMP2, Hypercars, and a specific profile for lower Nm wheelbases (4 Nm): https://www.patreon.com/posts/lmuffb-app-gamer-155277185