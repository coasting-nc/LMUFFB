FFB-HUB - Telemetry-Based Force Feedback App for Le Mans Ultimate and RaceRoom
==============================================================================

DOWNLOAD
--------

https://github.com/coasting-nc/LMUFFB/releases


INSTALLATION & CONFIGURATION
---------------------------------------

For both LMU and RaceRoom:

1. Extract the zip to a folder where you can write files, such as a folder
   in Documents or Downloads. Do not use Program Files.
2. Start FFBHUB.exe
3. Select your wheel under FFB Device.
4. Choose LMU or RaceRoom using the Game selector at the top of the app.
5. Run the game in Borderless Mode or VR (you can start the game before or
   after the app).
6. In RaceRoom, turn off FFB. In the app, set Front Axle tab -> Steer Torque
   Source to Steering Rack (recommended): RaceRoom's FFB settings then do not
   change what you feel. Game FFB follows RaceRoom's own FFB settings; with
   RaceRoom's FFB Strength at 0% the two feel the same.
7. In LMU, you can keep your usual force feedback settings: with the
   default Shaft Torque source (step 8) they do not change what you feel, so
   you do not need to change them when you switch between the app and LMU's
   own force feedback. You do not need to turn LMU's force feedback off or
   set its Strength to 0%; older guides and videos said so, but it is out of
   date.
   - Optional: turning off LMU's "Use Constant Steering Force Effect" may
     avoid a short bump when you leave or enter the car. On Logitech wheels,
     turn off LMU's TRUEFORCE if you feel a second force.
   - What each LMU setting changes with the app:
     https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/ffb_troubleshooting_guide.md
8. With the default Shaft Torque source, LMU's FFB settings do not change
   what you feel. With Front Axle tab -> In-Game FFB, LMU's Strength,
   Sensitivity, Minimum Steering Torque and Smoothing shape the force, as
   they do without the app; for LMU's plain force use Strength 100%,
   Sensitivity 100%, Minimum Steering Torque 0% and Smoothing 0, and set the
   strength in the app.
9. Enable LMU's 400 Hz telemetry (recommended). By default LMU sends its
   data 100 times per second. With 400 Hz telemetry, FFB-HUB gets each
   update sooner and the force feels cleaner. To enable it:
   1. Close LMU.
   2. Open the UserData\player folder inside LMU's install folder.
      FFB-HUB's notice has a button that opens it.
   3. Open Settings.JSON in a text editor.
   4. Search for Plugin Mask and set it to 1 (by default it is 4).
   5. Save the file and start LMU again.
   The status line then shows "Connected to LMU (400 Hz)". While LMU runs
   at 100 Hz, FFB-HUB shows a notice with these steps; you can dismiss it
   and reopen it with the yellow button next to the status.
10. Set Wheelbase Max Torque to your wheel's real maximum torque, choose a
   profile (see CHOOSING A PROFILE below) and adjust Master Gain.

When not in VR, make sure the game Display Mode is Borderless (prevents
crashes and minimizing, and lets FFB-HUB's on-screen messages appear over
the game).


WHERE YOUR SETTINGS ARE
-----------------------

- FFB-HUB keeps your settings and profiles in the settings-v2 folder next to
  FFBHUB.exe (profiles in settings-v2/user_presets). The folder button next
  to the profile list opens it.
- When you update from an older version, your settings and profiles are
  converted once, and the original files are kept in
  settings-v2/legacy-backup.
- To use a profile someone shared, use Import (any folder works), or copy it
  into settings-v2/user_presets. A profile copied into the old user_presets
  folder is imported at the next start.
- To go back to an older version, run it from its own folder.


UPDATING TO A NEW VERSION WITHOUT LOSING YOUR SETTINGS
------------------------------------------------------

To keep both the old and the new version of the app, in separate folders:

1. Extract the new zip to a new folder and close FFB-HUB if it is running.
2. Copy the settings-v2 folder from the old folder next to the new
   FFBHUB.exe.
3. If you are coming from a version before 0.8 (no settings-v2 folder), copy
   config.toml, the user_presets folder and, for RaceRoom, the r3e folder
   instead; they are converted at the first start.
4. Start the new FFBHUB.exe.

You can also make an extra backup of your current profile(s) using the Export
button in the app (in the profile bar at the top), and save them somewhere
safe. You can later use the Import button to bring them back.

If you no longer need the old version, you can delete its folder once you
have a backup of your previous settings and have checked that everything is
in the new version.

Alternative option (update "in place"):
The download contains only the app and its documents, never a settings-v2
folder, so you can also update "in place": your settings, profiles, car
bindings and logs are kept.

To do that:

1. Close FFB-HUB.
2. Make a backup of your existing FFB-HUB folder.
3. Copy the new app version into the existing app folder: extract the new zip
   into the folder that holds your current FFBHUB.exe, and choose "Replace the
   files" when Windows asks.
4. Start FFBHUB.exe. Your settings and profiles are as you left them.


CHOOSING A PROFILE FOR LMU (FFB-HUB 0.8.40 AND LATER)
------------------------

For direct-drive wheels:
- Pure Cornering (DD Default): the most direct and raw; strong cornering
  forces and kicks, added vibrations off. The default.
- Balanced Feel: all-round; every cue at a moderate level, with braking
  weight, understeer and slide rumble.
- Clean Steering + Lock-Up: steering-led, with lock-up and ABS vibrations
  and clear feedback under hard braking.
- Clean Steering: mostly the car's own steering force, few added effects.
- Minimalist Steering: the calmest; smooth, with soft kerbs.
- Classic Feel (Shaft Torque): for direct-drive wheels, like early versions of the app;
  light steering with strong cornering weight and rear cues.

Full description of each profile (effects on, off, stronger or weaker):
https://github.com/coasting-nc/LMUFFB#choosing-a-profile-lmu

Other profiles:
- T300 Default: Thrustmaster T300 and similar belt or gear wheels.

Your own and imported profiles appear at the top of the list. Profiles keep
their balance on any wheel, so you can use profiles made on a stronger or
weaker wheel; Steering Scale and Master Gain set the overall strength on
yours.


STRENGTH AND VIBRATION SETTINGS (LMU)
-------------------------------------

- Car Steering Strength (Front Axle tab): each car starts at a similar
  strength automatically. If one car feels too heavy or too light, adjust it
  here, also while driving or with a wheel button; FFB-HUB remembers it for
  that car on your computer. A higher value makes the steering lighter.
- Minimum Vibration Strength (General tab, Wheelbase Configuration): on
  weaker wheels, raise it if road, lock-up or other vibrations feel too
  faint. It belongs to your wheel, not to the profile.


WEAKER AND STRONGER WHEELS: SET THE STRENGTH WITH MASTER GAIN (LMU)
-------------------------------------------------------------------

The built-in profiles use the same share of your wheel's maximum torque on
every wheel, so on a weak wheel they feel light and on a very strong wheel
they can feel heavy. Keep Wheelbase Max Torque at your wheel's real rating
(lowering it also moves the safety limits) and change only Master Gain.
Master Gain scales the steering, the car cues and the vibrations together,
so nothing else needs changing. Starting points:

  Built-in profile                  As shipped   5 Nm wheel   25 Nm wheel
  Clear Cues All-Round, e-Sports       40 %       80-100 %    about 28 %
  Balanced Feel, Pure Cornering        44 %       80-100 %    about 31 %

- Strong wheels (about 25 Nm): lower Master Gain by about 30 %. Drivers on
  strong wheels settled at about 5 Nm at the heaviest steering, where the
  shipped value gives about 7 Nm.
- Weak wheels (about 5 Nm): raise Master Gain to 80-100 %, about 2 to 2.5
  times the shipped value. Going higher adds weight in normal corners but
  makes the hardest corners go flat at the wheel's limit. Lower Global
  Vibrations Strength only if the vibrations then feel too strong.
- Switching cars: within GT3, cars come out at a similar strength, so no
  change is needed. If one car still feels different, use Car Steering
  Strength for that car.

These are starting points from drivers' logs; adjust to taste.


BUTTON BINDINGS
---------------

- In the Button Bindings tab you can bind wheel or controller buttons to
  Master Gain, other settings, profile switching and Start / Stop Logging.
- Bindings work whenever LMU is running (garage, pits, menus or on track),
  even when FFB-HUB is not the active window. Settings that can only change
  while parked show a message if you press them while moving.
- Logging: with one button bound, it starts and stops logging. Bind a second
  button if you want separate Start and Stop buttons.
- On-screen messages confirm each change. Starting a recording shows a red
  circle and "STARTED RECORDING"; stopping shows a grey square and
  "STOPPED RECORDING" with the saved file name. They appear over the game in
  borderless or windowed mode, not in exclusive fullscreen or VR. You can
  turn them off with "Show overlay confirmation" in the Button Bindings tab.

Help us improve the app
------------------------

1. Report issues - For bugs and technical issues, opening a GitHub issue is MUCH BETTER than 
   posting on the forum. 
   GitHub issues: https://github.com/coasting-nc/LMUFFB/issues

2. For LMU, post screenshots, thoughts and settings to the LMU Forum Thread:
   https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/

RECORDING A LOG TO REPORT A PROBLEM
-----------------------------------

Whenever you run into a problem or feel something on the wheel you dislike, recording a
log right as it happens helps us see what occurred and fix it quickly.

1. Bind a wheel button to Start / Stop Logging (recommended):
   - Open the Button Bindings tab and find Start / Stop Logging.
   - Click to assign in the Increase / Toggle / On column and press a button on your
     wheel (Esc cancels).
   - With one button bound, it acts as a toggle: press it once while driving to start
     recording as soon as you feel the issue, and press it a second time to stop.
   - If you want separate buttons instead, bind a second button under Decrease / Off.

2. Overlay confirmation messages (optional):
   - The app shows overlay messages to confirm when it starts or stops recording a log.
   - To see them, tick Show overlay confirmation in Button Bindings, and run the game in
     Borderless mode.

3. Find the log and attach it to a GitHub issue:
   - Logs are saved in the "logs" folder next to FFBHUB.exe. If you change car or track
     while recording, the app starts a new log file.
   - Keep recordings short: start recording just before the problem and stop soon after
     it. A log grows by about 10 MB per minute of driving.
   - Open an issue on GitHub (https://github.com/coasting-nc/LMUFFB/issues), describe the
     problem and attach the .log files, or zip the whole logs folder and attach the zip.
   - GitHub limits single attachments to 25 MB (about two minutes of driving). For a
     larger file, upload it to a file-sharing site (for example Google Drive, OneDrive or
     Dropbox) and post the link in the issue.



TROUBLESHOOTING
---------------

Troubleshooting questions and answers (setup, strength, kerbs, grain,
oscillation, braking, slides, vibrations, app messages, RaceRoom):
  https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/ffb_troubleshooting_guide.md
Guide to every effect (what each control does and how to tune it):
  https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/ffb_effects.md
Tip: you can paste the links to these two guides into an AI chat assistant,
describe what you feel, and ask it which settings to change.

The most common questions:

No force at all
 - Check that FFB Device is your real wheel, that the status line says
   "Connected to Le Mans Ultimate" (or RaceRoom), and that Master Gain and
   your wheel software's strength are not very low.

Too weak or too strong
 - Use Master Gain (see "Weaker and stronger wheels" above). If only one car
   feels different, use that car's Car Steering Strength (Front Axle tab, or
   a wheel button while driving).

The wheel oscillates on straights or jerks on corner exits
 - Lower Rotation Kick and SoP Self-Aligning Torque (in the Easy view: Rear
   Step-out Cue and Kick Strength), and keep your hands on the wheel at
   speed.

Kerbs feel too harsh
 - Try Kerb Softening (Preview) (Front Axle tab), or set Steering Force
   Response to Responsive. In the Easy view, move Steering Smoothness to the
   right. Kerb Calming only calms the rear cue on kerbs.

Too much vibration while braking
 - Lower Lockup Strength. A shake when ABS works comes from the game's own
   force: move Steering Smoothness to the right, or raise Steering Smoothing
   to about 8 ms.

The force goes the wrong way
 - Tick Invert FFB Signal.

FFB-HUB says it could not set up its settings folder, or cannot save settings
 - Move the whole FFB-HUB folder out of C:\Program Files or a synchronised
   folder, for example to Documents or Downloads, and start it again.

The app has too many options
 - Use the Easy view (top of the window).

Any other issue
 - PREFERRED: Open a GitHub Issue: https://github.com/coasting-nc/LMUFFB/issues
   with a log (see "Recording a log" above).
 - Alternatively, post in the LMU forum thread:
   https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/

HOW THE STEERING WORKS IN LMU (0.8)
----------------------------------

With Shaft Torque, the app chooses a starting steering strength for each car.
LMU's Strength, Steering Torque Sensitivity, Minimum Steering Torque, and
Smoothing settings leave this steering unchanged. You can adjust the connected
car's strength in Front Axle, also while driving.

Start with Pure Cornering (DD Default) for a direct, cornering-led feel with
the added vibrations off. It is the first-run LMU profile. T300 Default is
tuned for the T300 with Lock-up Vibration enabled. Enter your wheel's actual
Wheelbase Max Torque and use Master Gain and Steering Scale to adjust the
strength.

When upgrading, the former Default LMU selection becomes T300 Default. The
former Classic Feel selections become Pure Cornering (DD Default). Your own
profile files are kept. Review the app's upgrade notice for settings that
needed adjustment.

In-Game FFB (advanced). Select In-Game FFB under Front Axle → Steer Torque
Source to use LMU's own steering feel. Set LMU Strength to 100% for this
choice. LMU's other steering settings still apply, and its Smoothing can make
the steering feel later. All built-in LMU profiles start with Shaft Torque.
Shaft Torque (the default) is not affected by LMU in-game settings, while
In-Game FFB is the same as Shaft Torque with LMU settings added to it, like
smoothing, sensitivity, minimum force, etc.


FAQ
---

Q: Does the app constitute an unfair advantage ("cheating")?

A: No. Multiple wheelbase manufacturers already provide or are implementing 
telemetry-based force feedback (including VNM, Simucube, and Simagic). 
By the same logic, those would constitute an "unfair advantage" too.

Additionally, bassshakers/transducers, active pedals, motion platforms, and 
other simracing equipment also give similar additional telemetry-based 
information (tire lockup, wheelspin, car behavior, etc.), and are not 
considered an unfair advantage either.

The app allows everybody to have the option of having additional 
telemetry-based feedback information, not just the owners of expensive 
equipment or particular wheelbases.


Q: Does the app have an option to remove the feeling of flatspots vibrations 
from FFB? Is that an unfair advantage?

A: No. The app used to have an option to soften one chosen vibration, like the
similar option in Simucube's and other wheelbase software, so it was a
legitimate feature. Despite its name ("Flatspot Suppression"), it did not
target flat spots, and early testing showed it had no noticeable effect. It
has been removed from the app.


Q: Where does the app get its data from the game?

A: From the official data interface that LMU provides for external apps,
introduced with LMU 1.2 in December 2025.


UPCOMING FEATURES
-----------------

* Wet Weather Haptics (Hydro-Grain): vibration cues telling when the tires 
  are on dry or wet surface, and if there is grip or not. This tries to 
  replicate some the particular wet track grip and dynamics that can be felt in 
  real life cars.
* Support for other Sims (AC Evo, AC, ACC, rF2).


FEEDBACK & SUPPORT
------------------

For feedback, questions, or support:
- GitHub Issues (RECOMMENDED for bugs): 
  https://github.com/coasting-nc/LMUFFB/issues
  GitHub issues are easier to track and are reviewed regularly.
- LMU Forum Thread for the FFB-HUB app: 
  https://community.lemansultimate.com/index.php?threads/lmuffb-app.10440/
  Best for general discussion and sharing settings.


For full documentation, advanced settings, and tuning tips, 
see README.md or visit:
- FFB Tuning Recommendations: https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/FFB%20Tuning%20Recommendations.md
- Troubleshooting questions and answers: https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/ffb_troubleshooting_guide.md
- Guide to every effect: https://github.com/coasting-nc/LMUFFB/blob/main/docs/user_guides/ffb_effects.md
- Main Project Page: https://github.com/coasting-nc/LMUFFB



VIDEOS, REVIEWS, AND TUTORIALS
------------------------------

For the LMU version:

* UKOG: https://www.youtube.com/watch?v=4OVys-06StM
* Gamer Muscle: https://www.youtube.com/watch?v=CQJRmhMaoPU
* Step-by-step guide by Dalking on how to tune the app: https://www.youtube.com/watch?v=qAvCqoPBkys

To find and share app profiles, see:
* Dalking LMUFFB / FFB-HUB profile, developed for a 18 Nm VNM wheelbase, from his discord: https://discord.gg/xfwJwUa
* UKOG discord, which has a section with user profiles and discussions for specific wheelbases: https://discord.gg/ukog
* Gamer Muscle Patreon (free): from which you can download GM profiles for GT3s, LMP2, Hypercars, and a specific profile for lower Nm wheelbases (4 Nm): https://www.patreon.com/posts/lmuffb-app-gamer-155277185


===============================================================================
RFACTOR 2 COMPATIBILITY
===============================================================================

Note: rFactor 2 is NOT SUPPORTED in v0.4.0+. For rFactor 2, please use 
earlier versions of lmuFFB (v0.3.x). See the releases page for v0.3.x 
downloads:
https://github.com/coasting-nc/LMUFFB/releases

rF2 will be supported again in a future version, in particular to compare 
the app's grip feel with the grip that the game reports for non-DLC cars.

===============================================================================
SUPPORT FOR OTHER SIMS
===============================================================================
 
Support for AC, ACC, ACE is planned for a future release. See https://github.com/coasting-nc/LMUFFB/issues/30

LMU PROFILE UPGRADES
--------------------
When upgrading from an older version, keep legacy_lmu_profiles.toml next to
the executable. It lets FFB-HUB preserve a selected or car-bound DD (Yaw),
T300 (Yaw), or V0.7.66 Raw profile as a user copy. Any edits in your current
settings are kept. Fresh installations do not use these retired profiles.
