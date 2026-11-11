# Kill Switch test report

Headless browsers, driven by Playwright against the built file. The page was served locally. The game itself makes no network requests. Gamepad input was a scripted stand-in for `navigator.getGamepads`. No `gamepadconnected` event was dispatched in the pad probes.

45 checks ran. 0 failed.

## PASS

- Load with the debug flag off: no debug API, boot screen shows, no console errors, no page errors.
- Load with the test flag: debug API is present. It is not shown in the UI, the how-to, or CONTROLLER.txt.
- Click the opening prompt. Title screen appears.
- Endless is locked before a win.
- Start a run: title, Easy, Mara Quill, deploy. Play screen appears.
- Gamepad stub is what the game reads.
- Left stick moves the player.
- Right stick fires.
- LB starts Pip protocol.
- Stick layout Alt A, with an empty mapping string, still aims and fires on the remapped axis.
- Keyboard W moves the player.
- A second pad's Start opens drop-in.
- Choosing a second squadmate spawns that player and a second drone.
- Salvage drops and is picked up.
- Buying Field Repair spends salvage.
- SYNOD spawns in the Heart with shutters.
- Rifle fire drops SYNOD's health (1800 to 1461 on Easy, player kept alive by a test-only flag).
- The rest of SYNOD's health goes through the normal damage function. Stepping on the switch opens victory. Endless is stored locally.
- An Endless run saves a high score when the squad is killed through the normal damage function.
- Escape opens pause.
- Settings change music, rumble, and graphics quality.
- Resume returns to play.
- Touch stick moves, and the PIP button starts protocol.
- Rumble calls are made, and a throwing actuator, a rejected promise, and a missing actuator do not throw.
- Speech that throws still shows the subtitle.
- Resizing to 1024x768 keeps the session running.
- No requests left the local page.
- No page errors on the main Chromium run.
- No console errors on the main Chromium run.

Chromium and WebKit each also passed:

- Empty mapping string, pad only at index 1 (index 0 null), `connected` omitted, no connect event fired. Pressing X (button 2) leaves the audio prompt for the title.
- Toast text is "Controller: Xbox 360 Controller connected".
- The settings diagnostics line includes the pad id, index, and `(empty)` mapping.
- D-pad down then up moves the title highlight and returns it.
- A activates the focused menu button (Start run opens difficulty).
- The same empty-mapping pad's left stick moves the player in play.
- With Alt A saved, a pad whose mapping is `standard` still uses Xbox axes 0–3 (diagnostics say `standard-forced`) and the right stick fires.
- Those probe pages had no page errors.

## NOT TESTED

- A physical Xbox controller, including the owner's Bluetooth pad on a MacBook Air.
- Real Mac Safari (WebKit here is Playwright's headless WebKit, not Safari on macOS).
- A real iPad.
- Real rumble feel.
- A person listening to the music, effects, or voices.
- A full human playthrough.
- 60 fps on iPad hardware.
