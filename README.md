https://github.com/user-attachments/assets/8620694f-5708-4235-a0a2-1496ae8cc258

![LegendEye 7](docs/hero_7.png)

https://github.com/user-attachments/assets/7855cefc-193a-49ce-abe8-087d9ad37bb2

## ⬇️ Download

<a href="https://github.com/Encapsulation/LegendEye/releases/latest/download/LegendEye.exe"><img src="docs/download-button.png" alt="Download LegendEye" width="300"></a>

**On Linux:** see the [Linux guide](docs/LINUX.md).

One file: no installer, nothing to unpack. To update, replace the exe, or turn on **Install updates** under **Settings > App** (on Linux, run the install command again); your settings and calibrations are kept. [All releases](https://github.com/Encapsulation/LegendEye/releases)

**VirusTotal (7.0.1)** — [0 of 65 engines flagged this file](https://www.virustotal.com/gui/file/a7bd6452bfdd7a1b3ed0e20059cda90331ae9a960096458c063ee4ea7339c558). Microsoft Defender found no threats.  
SHA256 (7.0.1): `a7bd6452bfdd7a1b3ed0e20059cda90331ae9a960096458c063ee4ea7339c558`

Windows may show "Windows protected your PC" the first time, because the app isn't code-signed yet. Click **More info**, then **Run anyway**.

# LegendEye


Eye tracking, face tracking and dynamic foveated rendering for the **Bigscreen Beyond 2e**. Other headsets with eye cameras: experimental, see [Other headsets](#other-headsets-experimental). Eye and face tracking for VRChat, Resonite, ChilloutVR and Basis VR. Foveated rendering for SteamVR games. In 15 languages. Free to use.

![LegendEye: eye tracking, face tracking and foveated rendering for the Bigscreen Beyond 2e](docs/hero_6.png)

## What's new in 7.0.1

### Fixed

- Widen: weak or missing on everyday widens. Full widen needs less effort
- Widen: getting weaker when used repeatedly, or after one very strong widen
- Widen: blocked while looking around until the first strong widen of a session
- Widen: false triggers with closed eyes

Too much or too little widen: Lids > Widen > Sensitivity, 0.50 to 2.00

## What's new in 7.0.0

### New

- Single-eye tracking for a lazy, missing or static (prosthetic) eye: gaze, eyelids, expressions, foveated rendering. Auto-detected in calibration, manual under Eyes > Eye camera
- Single-eye tracking: independent eyelid for the untracked eye, winks included
- Basis VR output over OSC (experimental). Output > Basis. Uses the same port as VRChat, run one at a time
- Support for the Babble 1.2.0 pre-release face models, optional update check
- Global expression sensitivity slider
- Squint: "Close nearly shut lids" option, for eyes that stay open with "Squint takes over the lid"
- Calibration export and import: one encrypted file per calibration, works on any PC. In Profiles

### Other headsets (experimental, untested on hardware)

- Direct eye camera input: Steam Frame, Pimax Crystal / Crystal Super (QLED and micro-OLED) / Dream Air / Dream Air SE, Vive Pro Eye, Pico Neo 3 Pro Eye, Pico 4 Pro (rooted), Pico 4 Enterprise, Varjo, HP Reverb G2 Omnicept, Somnium VR1, Play For Dream MR Enterprise, Magic Leap 2, StarVR One, FOVE 0, Pupil Labs add-ons, EyeTrackVR boards, custom cameras
- Through a third-party program: PlayStation VR2 (jailbroken, firmware 6.00), Quest Pro (rooted)
- Separate eye model for non-Beyond cameras, works before calibration
- Steam Frame, Pimax: headset's own gaze as an option, eyelids and expressions from LegendEye
- Mirrored camera detection in calibration
- Manual and automatic recenter

### Tracking

- Gaze: better straight-ahead accuracy in upgraded calibrations
- Frown: more gradual, full at the calibrated full frown, also with a shifted headset
- Widen: gradual from half to full, scaled to the widest of the session
- Brows up: less crosstalk from widen
- Brows: smoother switching between up and down
- Frown: fewer false triggers from half blinks
- Widen, brows up: wider resting level correction for headset shift
- Widen: resting level after 1 s, was 5 s
- Widen: fewer false triggers from looking around, new calibrations
- Widen: fewer false triggers looking down

### Fixed

- Frown weakened by high squint sensitivity
- No tracking pause with the headset off near a reflective surface
- Missing face camera modes on cameras rotated in Windows
- Stretched image from face camera crop
- Wrong headset name in the FOV report
- Face camera: no hint when a fast mode crops the view

## What's new in 6.1.0

https://github.com/user-attachments/assets/daa4e6a8-4272-49be-b624-8c4f55d282b6

### New

- In-app updater, Windows: Settings > App > Install updates (default off). SHA-256 check, previous version kept as LegendEye.old.exe
- Upgrade: result kept even if not better in every check, marked (LE6 Optional). Gaze error and blink gaze jump, new and old, in Profiles. Old calibration stays active until Use it now
- Upgrade: calibrations that got no change in 6.0.0 or 6.0.1 can be upgraded again
- Whole calibration training, RTX 5090: 11.3 min → 5.9 min
- Training steps, RTX 3080 on Linux: more than 2x faster
- Idle CPU with SteamVR closed: 2.3 % → 1.0 % of one core
- VIVE Facial Tracker on Linux: should work, untested ([Linux guide](https://github.com/Encapsulation/LegendEye/blob/main/docs/LINUX.md))
- Reason shown when tracking stops, e.g. which program uses the eye camera
- Message in the window and in the headset (Windows) when VRChat stops taking tracking data
- Keyboard control: live view, range sliders, Update button, Esc in dialogs

### Widen, squint and brows

- Widen and brows up: scale follows the range of the current wearing, not only the calibration day
- Widen: full at 75 % of the range, was 100 %
- Brows down: gradual from slight to full
- Brows: resting level followed while tracking, for a headset that sits differently than at the calibration
- Brow smoothing: default 1.0 → 3.0, less delay. A changed value is kept
- Widen: small wobbles smoothed more, real widens unchanged
- Fixed: widen and brows triggered by fast eye movements and by looking around
- Fixed: brows shown in the first seconds, before the resting level is known, and with the lids shut
- Fixed: short frown at the start and end of a squint
- Fixed: squint dropping to 0 for up to 0.1 s in a fast squint

### Pupils

- Fixed: avatar pupils opening again in steady bright light, and one squinting eye holding the pupil size back
- Fixed: avatar pupils opening during a squint
- Fixed: avatar pupils never reaching the avatar's smallest and largest size (0.15 to 0.85 sent, now 0 to 1)
- Fixed: avatar pupils staying at their smallest size about 1 s too long when it gets dark
- Fixed: Avatar pupil size also raised or lowered the smallest and largest pupil, now only the size at rest
- Fixed: avatar pupils changing size when looking around
- Fixed: avatar pupils closing partway in a look or a widen before bright light and dark were both seen

### Calibration

- Fixed: Short brows skipped with Widen and squint off, brows not trained. If affected: recalibrate once
- Fixed: Brows: off not saved
- Fixed: wrong time estimate
- Fixed: Finish training not picking up the recording after a stopped training
- Fixed: failed LE6 fine-tuning not reported. Can be rerun in Profiles
- Fixed: widen, squint and brows switches not restored when switching back to an earlier calibration
- Fixed: training pausing over and over on some iGPUs
- Fixed: training falling back to CPU on low free VRAM when the GPU is not the first adapter
- Fixed: edge-of-view trace recording with the headset off. Now pauses and restarts the step
- Fixed: error with a missing calibration file or one from another PC. Now uses the standard model
- Fixed: Close SteamVR and upgrade stopping after about 3 s when SteamVR had started LegendEye
- Fixed: Space, Enter and Tab in dialogs going to the window behind

### Eye tracking

- Fixed: lid held shut after a wink when the eye was already open
- Fixed: lids snapping almost shut for about 0.1 s at the start of a fast squint
- Fixed: avatar eyes not closing in a quick blink during a squint (Squint takes over the lid on)
- Fixed: blink correction pushing the avatar's eyes up in quick blinks with some calibrations
- Both lids lowered together: avatar lids now follow your real lids directly, no longer more open than they are. Winks as before
- Fixed: avatar eyes fully shut in a strong squint
- Fixed: lids jumping about 20 % open when opened slowly
- Fixed: old eye values mixed in after a camera dropout
- Eye delay and Face delay: applied without restarting tracking
- GPU that can't run the eye model: automatic switch to dGPU or CPU

### Face tracking

- Automatic recovery after another program used the camera and after a GPU driver reset
- Message when another app or Windows blocks the camera
- Fixed: second camera with the same name not selectable
- Fixed: skipped faces in the guided calibration losing their ranges
- Fixed: Skip not stopping the voice

### VRChat, Resonite, ChilloutVR

- Fixed: avatar eyes frozen after a camera dropout or Stop. Now reset to open, looking ahead
- Fixed: eye values lost during world load. Now resent about once a second
- Fixed: no gaze and one lid value for both eyes on face tracking avatars after wearing an avatar with a parameter named FT, until VRChat was restarted
- Fixed: frown missing on avatars that only have BrowPinch
- Fixed: frown at 75 % strength on some avatars with VRChat's built-in face tracking
- Fixed: widen missing on avatars that use EyesWiden
- Fixed: lids clipping through the eye when squint and lid close together
- Fixed: switching between two open VRChat windows

### Foveated rendering

- SteamVR driver files updated together with LegendEye, status shows the actual state
- Fixed: no gaze after SteamVR switched the headset off and on
- LegendQuad: support for games that query the views more than once per frame
- LegendQuad: support for runtimes that recommend multisampled swapchains
- LegendQuad: failed merge now shows the game's own image

### App

- Fixed: avatar-linked profile overwriting changes when tracking starts
- Fixed: live view at 5 fps while recording with the headset on
- Fixed: profiles lost in a crash or power cut while saving
- Fixed: Streamer mode not covering the face camera and avatar name, and turned off by loading a profile
- Missing translations added (14 languages), local date formats, cut-off texts, button contrast in all themes

### Linux

- USB face cameras, hotplug included
- Fixed: no start with Japanese as the language
- Fixed: Korean glyphs, mixed bold and thin letters in Russian, Ukrainian, Japanese and Chinese
- Install script: repairs an incomplete GE-Proton
- Menu start: message when a component is missing
- Games with LegendQuad in the launch options start when LegendQuad can't be set up
- LegendQuad: gaze directly from LegendEye when SteamVR has none
- SteamOS: password setup in the script, camera access survives system updates

## What's new in 6.0.1

### Fixes

- Upgrading a calibration no longer stops partway when you didn't blink while relaxing in the recording. New calibrations get the new eye model in that case too.
- If only the brow part of an upgrade works, you now keep it.
- A new calibration that already tried the new eye model no longer shows **Upgrade**.
- If an upgrade can't finish, LegendEye now shows why, and **Export logs** includes the details.
- The **Eye movement** and **Limit** sliders for your avatar no longer affect whether an upgrade is accepted.
- Upgrades have more time on slow PCs, and **Cancel** works right away in every step.
- Recordings that can't be upgraded are now recognized earlier, with the reason.
- Guided mouth calibration: the examples for **tongue up** and **roll your tongue** now show what to do. If you can't make a face, press **Skip**, and its current range stays.

## What's new in 6

### New

- **Linux support**: LegendEye runs on Linux through Proton, with eye tracking, calibration, brows and VRChat. One command installs everything, and the Beyond 2e's eye cameras work without a kernel patch: [Linux guide](https://github.com/Encapsulation/LegendEye/blob/main/docs/LINUX.md).
- **New eye tracking model**: 42% less gaze error during blinks and 47% less right after them than version 5. New calibrations test it on your own recording and use it when it tracks better for your eyes. If it isn't better in every check, it is saved beside your calibration for you to try. This adds about 3 to 10 minutes to training.
- **Upgrade your calibrations**: An **Upgrade** button next to each calibration retrains it for version 6 from its saved eye images (kept for your two newest). No new recording. Tick several to upgrade them in one go. A better result is added as a separate "(LE6)" calibration, "(LE6 Blink)" if only blinks got better, or "(LE6 Brows)" if only brows were added. LegendEye switches to it if you upgraded the one in use. A result that isn't better in every check is kept too, as "(LE6 Optional)", with its numbers next to the old ones: it is only used when you choose it. Your original stays as it is.
- **Foveated rendering only**: A gaze-only mode for sims and other games without avatars. LegendEye tracks only your gaze, 1.1 ms from camera frame to gaze. Switch to **Advanced**, open the **DFR** tab, turn on **Foveated rendering only**, then restart SteamVR.
- **Foveated rendering filter**: A new gaze filter for SteamVR games. The sharp area is back on your gaze sooner after a blink.
- **Wide sharp area**: A new LegendQuad preset on the **DFR** tab. It spreads Balanced's pixels over a wider area. The sharp part reaches 14.4° from the center, and the very center is a little softer. No extra GPU load (RTX 3080, simulated headset).
- **Real-time dynamic inference device selection**: Auto now picks where eye tracking runs while you play. When a game needs all of your dGPU, tracking moves to your iGPU, or to your CPU if it has 12 threads or more, and back when there is room. On Linux it uses the CPU. With foveated rendering on, tracking stays on your dGPU. Beside a test game using all of the dGPU, tracking there cost about 3 to 7% of the game's fps, nothing measurable on the iGPU or CPU (RTX 5090, Ryzen 7 7800X3D). To keep tracking on one device, pick it under **Run models on** (Settings > Performance).
- **Unload idle models**: A new switch for Auto, off by default. After a minute on one device, LegendEye unloads its models from the device it left. Tracking keeps running while they load again. Turn it on under Settings > Performance.
- **Minimum tracking rate**: Lets LegendEye track fewer camera frames while a game uses all of the GPU that tracking runs on. Off by default (Full). Choose 45, 30 or No minimum under Settings > Performance. This replaces the Half setting.
- **Brows from the short calibration**: Short brows now sets up frown and brow raise too, so the long brow step is optional. Upgrading an older calibration made with Short brows adds them too, with no new recording.
- **Training progress**: Calibration training and upgrades show each step, the time left and the time so far.

### Improved

- **Lower latency**: 2.2 ms from camera frame to gaze and expressions when tracking runs on your GPU, was 3.7 ms.
- **Eye tracking keeps going when your GPU is busy**: With the GPU nearly full, version 6 tracked at 65 to 90 Hz, version 5 at 24 Hz (RTX 5090, 75 Hz test load).
- Quick blinks now close the avatar's eyes further.
- While you are in VR, LegendEye's own window draws less often, which leaves more for your game. Click it for the full rate.
- Guided mouth calibration gives you up to 8 seconds to make each face, shows a drawn example, and can be paused.
- Training needs less free memory to start, and tells you what to close if there isn't enough.

### Fixes

- Face tracking now pauses while the headset is off in every mode, including Babble (default) and VIVE (default).
- Training that stops responding is restarted once by itself. If it still can't finish, your recording is kept and you can finish training later.
- Tracking no longer pauses for a moment during the first minute.
- With tracking on the CPU, quick eye movements no longer change widen and brows slightly.
- Winking no longer squints the eye you keep open.
- Quick squints now ease in smoothly instead of lagging and then jumping.
- Calibration button text no longer gets cut off.

### Updating

Replace `LegendEye.exe`. Your settings and calibrations are kept. To upgrade a calibration you already have:

1. Finish your game. LegendEye closes SteamVR for the upgrade (on Linux it asks you to).
2. Switch to **Advanced** at the top right and open **Profiles**.
3. Press **Upgrade** next to the calibration, or tick several and press **Upgrade selected**. With SteamVR open, the button says **Close SteamVR and upgrade**. It takes about 5 to 25 minutes each, depending on your GPU, and uses it heavily.
4. When it is done, LegendEye switches to the new one if you upgraded the calibration in use. For any other, or for one marked (LE6 Optional), press **Use it now**.

If a calibration says it has no saved eye images, calibrate again to get the new model.

## What's new in 5.3.5

### Fixes

- **Eye and brow jitter on native face tracking avatars** — On avatars that use VRChat's native face tracking (such as MustarFT 2.0), LegendEye sent the eye and brow values twice: once through native face tracking and once as avatar parameters. These avatars copy the native values into those same parameters, so two sets of slightly different values were fighting every frame. LegendEye now sends eye and brow values on these avatars only through native face tracking.
- **Native face packet order** — The eye and face tracking threads now merge and send VRChat's native face data one at a time, so an older packet can no longer be sent after a newer one.

### New

- **Eye params on native face avatars** (Advanced → Output → VRChat) — Off by default. Added for avatars that use native face tracking but don't copy the eye and brow values into their own parameters: turn it on to also send LegendEye's eye and brow parameters to them.
- **Alien and Wolf faces** — Two new looks for the face preview.

## What's new in 5.3.4

### New

- **Eye and face delay** — Set each delay independently from 0 to 1,000 ms to sync tracking with voice processing. Both default to 0 ms.
- **Face strength** — Adjust all facial movements with one slider while keeping your per-shape limits.
- **Face smoothing** — Optional smoothing is now available in Babble (default) and VIVE exact modes. It starts off in both.

### Fixes and improvements

- Built-in face tracking now clears tongue movement when the jaw closes. This should help prevent tongue PhysBones from staying active and clipping through the chin.
- Starting two recordings within the same second now keeps both. Stopping a recording while a camera frame is arriving is also more reliable.
- Reduced background work while LegendEye is minimized or in the tray, and reduced memory allocations during pupil tracking.

## What's new in 5.3.3

#### Fixes
- **Profiles → Calibrations:** restored the **Use**, **Rename**, and **Delete** buttons on each saved calibration so you can switch between calibrations again.
- **Calibration rename:** clicking **Rename** now edits the name inline on that calibration's row (with **Save name** and **Cancel**, Enter to save, Esc to cancel) instead of opening a box at the bottom of the list.
- **USB face cameras (e.g. GC0308 MJPG):** accepted zero-padded trailing bytes after JPEG EOI (`FF D9`), fixing ~3 FPS frame drops on UVC cameras that align MJPG buffers with trailing zeros.
- **VRChat lip tracking radial toggle:** stopped the 3-second OSC refresh from re-sending `LipTrackingActive` and `ExpressionTrackingActive`, so turning lip tracking off in your VRChat radial menu no longer turns itself back on.

## What's new in 5.3.2

#### Changed
- The Start button's tooltip no longer mentions VRChat.
- When VRChat isn't open, the output line reads "not running" in gray instead of an amber warning.

## What's new in 5.3.1

#### Fixes
- Calibration in VR: every calibration picture now goes to SteamVR the same way as the eye-ring check.
- The path and center dot in the "center the path" step are sharper.
- Export logs now includes every log and state file LegendEye writes: the calibration step log, the logs of earlier calibration attempts, face tracking calibration state, the foveated rendering logs, and your graphics driver and SteamVR versions. No eye images unless you tick the box for them.
- The calibration log records what SteamVR shows at each step.

## What's new in 5.3

- LegendEye in 15 languages: English, Japanese, Chinese (Simplified and Traditional), Korean, German, French, Spanish, Italian, Portuguese (Brazil), Russian, Polish, Ukrainian, Indonesian and Thai. It starts in your Windows language. Change it any time with the globe button at the top.
- The calibration voice speaks your language too, and the captions in VR show in every script.
- Guided mouth calibration (experimental) for the Babble and VIVE models: LegendEye asks for one face at a time and sets each mouth shape's range itself. No sliders. In Model blend it calibrates both models at once. Face tab > Mouth calibration > Guided calibration.
- Calibration training works on graphics cards with less video memory: when the card can't fit the usual training, LegendEye trains in smaller pieces with the same result, using about a third less video memory. Training takes longer on those cards.
- The recenter dot no longer appears each time you put the headset on. To bring it back: switch the mode button at the top right to Advanced, open Eyes > Filter, and tick "Recenter when I put it on" in the Gaze Correction card. "Recenter now" works any time either way.

## What's new in 5.2

#### Resonite
- Eye and face tracking in Resonite, through Resonite's built-in face and eye tracking. No mod needed.
- Sends gaze, blinks, widen, pupil size and the full mouth: jaw, lips, cheeks and tongue.
- Squint and brows go out too. Resonite shows them with the BaballoniaEyeExpressions mod (needs ResoniteModLoader).
- Setup: if Babble isn't installed on your PC, add `-ForceBabble` to Resonite's launch options in Steam once. The Resonite tab under Output tells you whether you need it.
- LegendEye sends only while Resonite is running. Turn it off on the Resonite tab.

#### ChilloutVR
- Eye and face tracking in ChilloutVR, through ChilloutVR's built-in OSC face and eye tracking. No mod needed.
- Sends gaze, blinks, widen, squint, brows, pupil size and the full mouth: jaw, lips, cheeks and tongue.
- Sends only the 77 values ChilloutVR reads, so none get dropped, even when the frame rate dips.
- Setup in ChilloutVR: Settings > Implementation > OSC on, then set Eye Tracking Module and Mouth Tracking Module to OSC. On each avatar, turn on CVR/Face Tracking in the Quick Menu's Advanced Avatars page.
- Winks need an avatar with separate left and right blinks. How far the eyes turn is limited by each avatar's own eye settings.
- LegendEye sends to ChilloutVR while it is running and VRChat isn't. Turn it off on the ChilloutVR tab.

Both games were tested on real eye and face recordings and live in game.

## What's new in 5.1.9

#### Fixes
- Eye cameras other than the Beyond's own (custom eye trackers): LegendEye now opens the camera at its fastest frame rate. Before, it used the camera's default mode, so a camera that defaults to 30 fps ran at 30 even when it can do 60. The stock Beyond eye cameras already open at their fastest (90 fps) and are unchanged.
- Export logs: the camera log now lists every mode the eye camera offers.

## What's new in 5.1.8

#### Fixes
- Live tab: the eye camera feeds, the drawn eyes and the face preview now update with the camera, up to your monitor's refresh rate. Before, they updated 30 times a second, or 15 when LegendEye was not the focused window.
- Face tab: the face status and model badges no longer grow huge or run past the edge of the card. A long message shows as a short badge with one line of instructions under it.
- VIVE Facial Tracker: recovering from a tracker that stops sending pictures is more reliable. In rare cases LegendEye could crash, or keep the tracker busy, after a stall.
- Eye cameras running at 60 fps: eyelid smoothing always uses the camera's real frame rate. 5.1.7 did not always catch 60 fps cameras.
- Changing a setting and then the camera or source right after no longer restarts tracking with the previous camera.

## What's new in 5.1.7

#### Fixes
- Eye cameras slower than 90 fps (custom eye trackers): blinks were often missed. LegendEye took a blink for a broken camera frame and skipped it, so the eyes stayed open. Blinks now come through.
- Eye cameras slower than 90 fps: eyelid smoothing now runs at the camera's real frame rate. Before, it assumed 90 fps and smoothed about 3 times too much.
- The stock Beyond eye cameras (90 fps) track exactly as before.

## What's new in 5.1.6

#### Fixes
- VIVE Facial Tracker: when the tracker stopped sending pictures, face tracking could stay stopped until LegendEye was restarted. The reopen now always frees the tracker first, so tracking comes back by itself after a few seconds.
- Restarting tracking with a VIVE Facial Tracker no longer waits up to 2 seconds for the tracker to answer.

## What's new in 5.1.5

#### Fixes
- VIVE Facial Tracker: face tracking could stop after a settings change, and stay stopped. LegendEye now pauses before it reopens the tracker, waits longer while the tracker is busy, and tries again if it does not answer.
- When a face camera is open but sends no picture for 3 seconds, LegendEye reopens it by itself. Before, face tracking stayed stopped until you restarted it.
- Changing a setting on the Face tab restarts tracking once. Before, some changes restarted it twice in a row.
- VIVE (default) and Babble (default): blank camera frames are skipped. Before, one blank frame could mute the mouth for half a second.
- Export logs: the face camera lines also show unusable frames and camera reopens.

## What's new in 5.1.4

**Full face tracking support for VIVE and Babble trackers.**
- **VIVE (default):** full support for the VIVE Facial Tracker, with less delay. The mouth opens fully when you talk.
- **Babble (default):** full support for Babble trackers, official and DIY, with less delay.
- **Focus 3 and XR Elite face trackers** through the VIVE runtime.
- Tested on 8 avatar face tracking families, and works with VRChat native face tracking.
- LegendEye's extras (Remember my face, Face smoothing, picture fixes, calibration) are off by default. Turn off VIVE (default) or Babble (default) on the Face tab to use them.
- With either default on, the face is no longer held at rest while the headset is off.

The Babble model does the same job as Babble app, with less delay. If you used Babble app, LegendEye moves you to the Babble model. Close Baballonia so LegendEye can use the camera. Use Babble settings still brings over your crop, smoothing and calibration.

**VIVE app is now VIVE runtime (Focus 3, XR Elite).** It is for:
- Focus 3 and XR Elite face trackers: their lip data only arrives through the VIVE runtime over VIVE Business Streaming. The VIVE model needs the USB VIVE Facial Tracker camera, so for these trackers this source is the only way in.
- Sharing the tracker: if another app needs the VIVE runtime, LegendEye can't take the camera. With this source, both work.

For a VIVE Facial Tracker on its own, use VIVE model.

#### Fixes
- VIVE model: the mouth opens fully when you talk. Part of the jaw value from the tracker was left out.
- VIVE runtime source finds the VIVE runtime's files. Before, it missed them on most setups.
- Face tab: no red "no face camera" flash when switching the face source, and long status text no longer stretches the badges.

## What's new in 5.1.3

#### Fixes
- When SteamVR starts LegendEye, LegendEye now closes when SteamVR closes. Before, it stayed open after SteamVR closed, so Steam still showed SteamVR as running and the next launch failed with "already running". A LegendEye you open yourself stays open.

## What's new in 5.1.2

**Cleaner menus.** Tabs are now Live, Eyes, Lids, Face, Output, DFR, Profiles and Settings, all on one header row as pills, with the same pills for every sub-tab. Output holds VRChat and VRChat avatar (Resonite and ChilloutVR coming). Settings holds App, Performance and Recording. Calibrate and Align share one **Calibrate** button: yellow until you calibrate, green after. Easy and Advanced are in the **Mode** menu.

**USB face cameras work better (DIY and other non-VIVE cameras).**
- Cameras start in their own default mode, the way Babble opens them. A mode that keeps failing is skipped instead of dropping to 2 fps.
- **Camera mode** on the Face tab: Auto, or pick one of the camera's own modes (the best few are listed).
- **Camera picture** on the Face tab: rotate, flip, crop each edge, brightness and contrast, live for every face model and the preview. **Reset picture** puts it back.
- Nothing is taken from Babble's settings by default. Turn on **Use Babble settings** if you want Babble's crop and calibration.
- Virtual cameras open at their fastest frame rate.
- Widen and squint react properly on cameras under 60 fps.

**Live tab.** Bigger eye feeds. The tracking preview sits wide above the face camera, which keeps its real 4:3 shape. Click the preview to cycle stats, mouth zoom, lower face and full head. With face tracking on, it starts in the mouth zoom with the camera. The character and camera pickers are on the Face tab now.

**Face tab.** Two boxes: FACE MODEL (source, a colored model badge and a tracking badge, Find / Browse / More) and CAMERA. Face preview opens docked under the window. Face shapes opens beside it, and only once.

**Face rests with the headset off.** When LegendEye sees the headset is off, face tracking pauses too and the face goes neutral, so the mouth doesn't move from whatever the face camera sees. It starts again when you put the headset back on.

**Experimental: VIVE model on a non-VIVE camera.** Model blend now runs the Babble model alone on USB cameras. Turn on **VIVE model too (test)** to also try the VIVE model on that camera.

**Export logs** now shows the eye camera's listed, arriving and new-picture frame rates, and includes dfr.log, to help with custom trackers.

**Recording.** A **Browse...** button picks the record folder.

#### Fixes
- Readouts no longer show "-+0.00".
- Right after Start, the eye outlines and the tracking preview wait until your eyes are seen, instead of jumping around.
- Windows 3.1 theme: the Face tab's camera buttons and box titles show in full.

## What's new in 5.1.1

**Tracking now starts when you press Start.** LegendEye remembers whether you left tracking on or off and opens the same way next time. After updating it opens stopped once, so press **Start** the first time.

The "Start tracking on launch" switch on the Output tab is gone: Start and Stop are remembered instead.

**SteamVR needs to be running for tracking.** If you press Start with SteamVR closed, LegendEye waits and shows "paused - SteamVR off" until SteamVR starts (with "Pause when headset is off" on, the default).

#### Fixes
- With the face camera set to "both views" on the Live tab, the character and camera buttons stay in view.
- Export logs notes when SteamVR starts, to help track down what launched it.

Updating: replace LegendEye.exe. Your settings and calibrations are kept. If you calibrated with 5.0, press **Retrain expressions** on the Calibrate tab or do a new **Simple** calibration.

## What's new in 5.1

**If you calibrated with 5.0, retrain your expressions.** 5.0's training set up widen with about half its range, so widen could feel weak or hard to trigger. 5.1 trains it correctly. Press **Retrain expressions** on the Calibrate tab (no headset needed, your gaze and blinks stay as they are), or do a new **Simple** calibration.

Your settings and calibrations are kept: just replace LegendEye.exe. If tracking doesn't feel right with your old calibration, do a fresh one: try Simple first.

### Calibration
- Calibrate only your expressions: pick "Only the expressions above" to redo widen, squint and brows in about a minute. Your gaze and blinks stay as they are.
- Retrain expressions: one button on the Calibrate tab sets up widen, squint and brows again from your last calibration's recording. No headset needed, and your gaze and blinks stay as they are.
- Widen and squint steps guide you to open slowly to as wide as you can, and squint slowly to about three quarters.
- The Calibrate tab recommends Simple first, and every user starts 5.1 on the recommended calibration settings. Your spoken instructions and pace choices are kept.
- The Calibrations list shows what each calibration includes (gaze and blinks, or expressions only; widen, squint, brows) and its check result.

### Eye tracking
- Recenter with Space as well as the trigger, for sim racing and other games where your hands are off the controllers.
- Nudge left/right and up/down (Advanced, Eyes > Filter, under Recenter): shift your gaze by a few degrees after the recenter if it's off by the same amount everywhere. 0 by default, and every recenter sets it back to 0.
- Advanced mode shows live widen, squint and brow levels for each eye.
- Tracking rate on the Performance tab: Half tracks every other camera frame for about half the tracking work, for weaker GPUs or tracking on the CPU. Full is the default.

### Face tracking
- Tracking preview (beta): the Live tab can show a drawn face moving with everything LegendEye sends: gaze, lids, widen, squint, brows, pupil size, and with face tracking the jaw, lips, cheeks and tongue. Click the stats tiles to switch between the stats, a close view and the whole face, with the face camera picture beside it if you like. Five characters to pick from.
- Face preview window: the face camera picture (one or both views of the VIVE Facial Tracker) next to the tracking preview (beta).
- Face shapes window: shapes grouped by face region in sections you can open and close. In Both (blend), set how much of each shape comes from the Babble model and how much from the VIVE model, per shape or for a whole region, or leave it on Auto.
- More face filter controls: the jaw on its own, how strongly tiny twitches are held still, and how quickly fast moves show.
- Face smoothing default 0.70 for a steadier jaw, mouth corners and tongue. If you never changed it, 5.1 sets you to 0.70; your own setting is kept.
- Swap tongue left and right: a switch on the Face tab for avatars whose tongue moves to the opposite side.
- The VIVE model can use a network camera address.
- The Face tab tells you when Baballonia is holding the face camera, or when VRCFaceTracking is running alongside LegendEye.
- Find looks for Babble in more places.

### App
- Per-avatar profiles (Profiles tab): link a saved profile to the avatar you are wearing, and LegendEye loads it whenever you change into that avatar. Avatars without a link keep your current settings, and a switch turns it off.
- Lighter: eye tracking uses 107 MB of video memory (263 MB in 5.0), all models with face tracking 287 MB (432 MB), and about half the CPU, with the same tracking. Pupil size and the iris outline run on your GPU too.
- The Live tab shows face tracking frames per second and the slowest 1 % of frame times, which shows stutter an average hides.
- Face models on (Performance tab): run face tracking on a different GPU than eye tracking, or on the CPU. Same as eye tracking by default.
- CPU cores and CPU priority (Performance tab): choose which cores LegendEye runs on and its priority, to experiment with. Defaults are unchanged.
- Integrated GPUs work without extra memory set aside in the BIOS or graphics software; eye tracking uses about 75 MB there. In tests, a dedicated GPU was still faster and used less CPU (RTX 5090 vs the Ryzen 7 7800X3D's Radeon graphics), so the CPU and integrated GPU choices are marked experimental. Your PC may differ: try them and keep what works best.
- When the eye cameras won't start, LegendEye names the apps that may be using them (the Bigscreen Beyond Utility's eye tracking, Babble, PaperTracker, EyeTrackVR, another LegendEye, or any app Windows lists as using a camera, such as Discord or OBS) and tells you what to close.
- New version notice: when a newer LegendEye is out, an Update button in the top bar pulses to catch your eye. It opens the download page or, with **Install updates** on (Settings > App), downloads the new version, checks it and restarts LegendEye. Nothing is downloaded until you press it.
- Copy diagnostics (About): a short summary of your setup and what LegendEye is doing, ready to paste into Discord. Nothing personal is included.
- Export logs covers eye cameras and face tracking: camera open and stop events, face camera pictures (optional), what your avatar takes, your GPUs, memory and models, and recent status changes, so most problems can be found from one export.

## Other headsets (experimental)

**Not tested on these headsets yet.** LegendEye is made and tested on the Bigscreen Beyond 2e. Tracking on other headsets can be weaker. Eye models made for them may follow.

LegendEye runs on your PC, so standalone headsets (Steam Frame, Pico, Magic Leap 2, Play For Dream) need the PC on for eye tracking.

### Read directly

No other eye tracking program. **Native** = LegendEye reads the eye cameras by itself, nothing else has to run.

| Headset | Connection |
|---|---|
| Steam Frame | Native. Turn on Developer Mode on the headset, then type its address and once its password in LegendEye |
| Pimax Crystal / Crystal Super (QLED or micro-OLED, pick yours) | Native over USB. If no picture comes: Pimax Play, eye tracking on |
| Pimax Dream Air / Dream Air SE | Native over USB. If no picture comes: Pimax Play, eye tracking on |
| Vive Pro Eye | Native over USB. If no picture comes: SteamVR and SR_Runtime |
| Pico Neo 3 Pro Eye | Native. Turn on developer mode and USB debugging on the headset, then connect it by USB |
| Pico 4 Pro | Native, needs a rooted headset. Turn on developer mode and USB debugging on the headset, then connect it by USB. If it asks whether the shell may have root access, allow it |
| Pico 4 Enterprise, Magic Leap 2, Play For Dream MR Enterprise | Native. Turn on developer mode and USB debugging on the headset, then connect it by USB. LegendEye puts its own small app on the headset |
| Varjo Aero / XR-3 / VR-3 / XR-4 | Varjo Base, with eye tracking and **Allow eye tracking data streams** on |
| HP Reverb G2 Omnicept | Native over USB. If no picture comes: the headset's eye tracking software from HP |
| Somnium VR1 | Somnium VR1 Tool, its eye tracking calibrated once |
| StarVR One | StarVR Compass or ReStar |
| FOVE 0 | FOVE software, with a plan that includes the eye images |
| Pupil Labs add-on (Vive / Vive Pro / Vive Cosmos) | Native |
| Pupil Labs Neon add-on (Quest 3 / Pico 4) | Neon Companion app on its phone |
| EyeTrackVR boards, own eye cameras | Native. Enter a stream address, a serial port or the name of a USB camera for each eye |

### With a program that sends the eye pictures

Install it yourself and keep it running next to LegendEye. LegendEye links to it, but does not include it.

| Headset | Program | Also needed |
|---|---|---|
| Steam Frame | [FrameEyeCameraFeed](https://github.com/Curtis-VL/FrameEyeCameraFeed) |  |
| PlayStation VR2 | [PSVR2Toolkit](https://github.com/BnuuySolutions/PSVR2Toolkit) | Jailbroken headset on firmware 6.00. Run the jailbreak again each time the headset is switched on, before SteamVR. It can damage the headset: read [its guide](https://github.com/BnuuySolutions/PSVR2Toolkit/wiki/Jailbreaking-your-headset) first |
| Quest Pro | [Camera Network Relay](https://github.com/MenekoByte/Quest-Pro-Camera-Network-Relay) | Rooted headset |
| Pico Neo 3 Pro Eye | [eyecam](https://github.com/ivyyork5224/pico_eye_stream_etvr) | Developer mode |
| Pico 4 Pro | [PicoET-Enhance](https://github.com/WolalaQAQ/PicoET-Enhance) | Rooted headset |
| Pico 4 Pro / Enterprise | [PicoIPCameraDaemon](https://github.com/thoricelli/PicoIPCameraDaemon) | Rooted headset |

Developer mode, step by step (menu names can differ between versions):

- **Steam Frame:** Steam Settings > System > **Enable Developer Mode**, then **Set User Password** in the Developer section. Its address is under Steam Settings > Internet.
- **Pico:** in the headset's settings, open **About** and press the software version repeatedly until **Developer Options** appears. Turn on **USB debugging** there. ([Pico's guide](https://sdk.picovr.com/docs/FAQ/chapter_two.html))
- **Magic Leap 2:** Settings > About, press **Build number** seven times. Then turn on **USB debugging** in the developer options. ([Magic Leap's guide](https://developer-docs.magicleap.cloud/docs/guides/getting-started/enable-developer-mode))
- **Play For Dream MR Enterprise:** ask Play For Dream how to turn on USB debugging.

Use a USB cable that carries data, not a charge-only one. Put the headset on and allow the connection when it asks.

How to set one up:

1. Start what your headset needs (tables above).
2. In LegendEye, open **Eyes > Eye camera**, set **Camera** to **Another headset** and pick yours under **Headset**.
3. Press **Start**. Both eyes have to be upright. Close your left eye: it has to close in the left picture. If not, use the turn, **Mirror** and **Swap eyes** buttons.
4. Calibrate once. Without a calibration, gaze is off on most of these cameras. The calibration also finds mirrored eye pictures and turns them.
5. Steam Frame and Pimax: with **Use the headset's own gaze** on the same page, gaze comes from the headset's own eye tracking, eyelids and expressions from LegendEye. Try both and keep what works better.
6. Each time you put the headset on again, press **Recenter now** on the same page and look at the dot, or turn on **Recenter when I put it on**.

### Not supported

- **Vive Focus Vision, Galaxy XR, Apple Vision Pro:** they don't give their eye camera pictures to apps.
- **Vive Focus 3 and XR Elite with the eye tracker add-on:** not known yet. If you own one, plug the tracker into your PC by USB-C, and open an issue with what Device Manager lists for it (Properties > Details > Hardware Ids).

Working or not, please [open an issue](https://github.com/Encapsulation/LegendEye/issues) with your headset's name.

## Requirements
- Windows 10 or 11 (64-bit), or Linux through Proton ([guide](docs/LINUX.md))
- Bigscreen Beyond 2e with its eye-tracking cameras, or one of the [other headsets](#other-headsets-experimental) (experimental)
- SteamVR
- Turn off the eye tracking in the Bigscreen driver or software and close any other eye-tracking app. Only one app can use the cameras at a time.
- Optional, for face tracking: a Babble camera or a VIVE Facial Tracker, and the face model from your own Babble or VIVE install

## Getting started
1. Run LegendEye.exe and press **Start**. It sends to VRChat, Resonite, ChilloutVR and Basis VR directly, with no extra software needed.
2. Press **Calibrate**. **Simple** with the default settings is recommended: widen and squint on, short brows, extra blinks off. Widen and squint also keep your gaze steady when you widen or squint, so leave them on even if your avatar doesn't use them. Follow the voice: keep your head still and follow the dot with your eyes. It takes about 4 minutes, then your personal eye model trains. Training is much faster with SteamVR and VR games closed (on Linux, keep SteamVR open until it is done).
3. Optional, on Windows: let LegendEye start with SteamVR. It then waits in the tray, ready whenever you are.

### Foveated rendering
1. Run LegendEye.exe and press **Start**. It has to be tracking to send your gaze.
2. Click the **Easy** button at the top right, pick **Advanced**, and open the **DFR** tab.
3. For games with built-in eye-tracked foveated rendering: turn on **Dynamic foveated rendering** and restart SteamVR. The status reads "active in SteamVR". Only play sims or other games without avatars? Turn on **Foveated rendering only** instead: it tracks just your gaze and switches foveated rendering on for you.
4. For quad views games such as DCS World: click **Add a game...** and pick the game's exe, then start it with **Launch with LegendQuad**. Or click **Copy Steam launch option** and paste it into the game's launch options in Steam.

Calibration is optional for foveated rendering. It makes your gaze more accurate, so the sharp area follows your eyes more closely.

> Check the eye camera feeds in LegendEye before each session. The white glow near the edges is normal; dust, skin, and other contamination and debris near the center can cause issues, especially during calibration. If the center isn't clear, a lens puffer brush works best. Otherwise wipe gently with the included microfiber cloth; for stubborn debris, wrap the cloth over a blunted toothpick. Never use liquids or cleaning agents.

## Features
### Eye tracking
- Gaze, eyelids (with winks and blinks) and pupil size for avatars with eye tracking in VRChat, Resonite, ChilloutVR and Basis VR
- Widen, squint and brows, set up for your eyes in your calibration, each with its own switch, sensitivity, start point and output range
- Recenter with the trigger or Space, plus a small nudge if your gaze is off by the same amount everywhere
- Closed eyes stay closed, and frowning or squinting pulls your gaze off much less

### Calibration
- A head-still calibration that personalizes the eye model to you: Simple, or Advanced with paths fitted to your gaze range
- Named calibrations: every calibration is kept, and you can switch, rename, upgrade or delete them
- Expressions-only calibration and Retrain expressions, to redo widen, squint and brows without a full calibration
- Recenter with 1 or 5 dots, offered when you put the headset on
- Field of view check: how far your eyes turn and what each eye sees, as a report

### Face tracking
- The VIVE Facial Tracker, VIVE Focus 3 and XR Elite face trackers (through the VIVE runtime), and Babble trackers, official and DIY
- The VIVE model, the Babble model, or both blended (experimental)
- Tested on 8 avatar face tracking families, and works with VRChat native face tracking
- Face smoothing, and the range and maximum sent for every face shape, grouped by face region, with a per-shape Babble / VIVE mix in Both
- Face camera preview and a live tracking preview (beta) with seven characters
- Sends to VRChat directly, through VRCFaceTracking, or to other apps

### Dynamic foveated rendering (DFR)
- LegendEye's own SteamVR driver sends your gaze to games with built-in eye-tracked foveated rendering
- LegendQuad adds eye-tracked foveated rendering to games that support quad views, such as DCS World, with presets and brightness match
- LegendQuad blocks games with Easy Anti-Cheat or BattlEye unless you choose Allow anyway; it is recommended for single-player or offline games

### App
- Works with [LegendPanel](https://github.com/Encapsulation/LegendPanel), a VR performance panel that can also control LegendEye from inside VR
- Settings profiles, per-avatar profiles that load when you change avatars, and a Reset button on every settings card
- Easy mode with live readouts; Advanced mode with filters, per-eye lid tuning, eye movement scale and limit, near convergence, and pupil size and reaction
- Closes the avatar's eyes when the headset is taken off, and pauses when SteamVR closes
- Camera reconnects by itself after a USB drop, skips torn frames, and warns about a dirty lens
- Runs on the GPU by default (DirectML: NVIDIA, AMD or Intel), makes room when a game needs all of it, and falls back to the CPU automatically
- Export logs makes a report zip for problems, with an optional calibration report

## Using LegendEye with VRCFaceTracking (VRCFT)
LegendEye does face tracking itself now (see Features). If you prefer to keep running a mouth tracker such as Babble through VRCFaceTracking (VRCFT), install the LegendEye VRCFT module, so VRCFT combines LegendEye's eyes with Babble's mouth. VRChat accepts only one face tracking message at a time: without the module, the two overwrite each other.
1. Download `LegendEye-VRCFT-Module-1.1.0.zip` from the [module release](https://github.com/Encapsulation/LegendEye/releases/tag/vrcft-module-1.1.0) and install it in VRCFT: **Module Registry**, then the **Install from .zip** button next to the search box. Avatars set up for VRChat's native face tracking need a VRCFT version that sends it.
2. In LegendEye, click **Advanced** (top right), open the **Output** tab, and in the **VRChat** box set **OSC port** to `9400` and **Native face** to **Always**.
3. In VRCFT, uninstall or disable **Bigscreen's Beyond module** (it would take the eyes), and keep **LegendEye above Babble** in the module list. In Babble, turn its own eye tracking off. VRCFT's log shows whether LegendEye data arrives.
4. Start LegendEye, Babble and VRCFT. Eyes, blinks and pupils come from LegendEye, the mouth from Babble. VRCFT adds about 6 ms; without a mouth tracker, keep the normal setup (no module) for the lowest latency.

## Help
- Report problems at [Issues](https://github.com/Encapsulation/LegendEye/issues). In the app, click **About** and then **Export logs**, and attach the zip.

## License
Free to use; all rights reserved. See LICENSE.txt. Third-party components are listed in THIRD_PARTY_NOTICES.txt.

## Star History
<a href="https://www.star-history.com/#Encapsulation/LegendEye&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Encapsulation/LegendEye&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Encapsulation/LegendEye&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Encapsulation/LegendEye&type=Date" />
  </picture>
</a>

## Demo videos

https://github.com/user-attachments/assets/e355732c-f763-4491-8cbc-104bee171a90

https://github.com/user-attachments/assets/6669fe4a-ca21-4385-8b5a-49e3ea01fefb
