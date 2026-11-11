# Kill Switch test report

Headless Chrome, driven by Playwright against the built file. The page was served locally so the browser would allow storage and input. The game itself makes no network requests. Gamepad input was a scripted stand-in for `navigator.getGamepads`, using the standard button and axis indexes, not a physical controller.

29 checks ran. 0 failed.

## PASS

- Load with the debug flag off: no debug API, boot screen shows, no console errors, no page errors.
- Load with the test flag: debug API is present. It is not shown in the UI, the how-to, or CONTROLLER.txt.
- Click the opening prompt. Title screen appears.
- Endless is locked before a win.
- Start a run: title, Easy, Mara Quill, deploy. Play screen appears.
- Gamepad stub is what the game reads.
- Left stick moves the player (about 174px over 45 frames).
- Right stick fires (bullets spawned).
- LB starts Pip protocol (overcharge timer and cooldown both moved).
- Stick layout Alt A, with an empty `mapping` string and the right stick on a non-standard axis, still fires.
- Keyboard W moves the player up.
- A second pad's Start opens the drop-in screen.
- Choosing Bram Holt spawns a second player and a second drone.
- Destroying sentries drops salvage and it is picked up (0 to 18 on Easy).
- Buying Field Repair spends that salvage (18 to 6, rank 1).
- SYNOD spawns in the Heart with 4 shutters.
- Rifle fire, with the player kept alive by a test-only flag, drops SYNOD from 1800 hp to 1461 hp.
- The rest of SYNOD's health is removed through the normal damage function. Stepping onto the switch opens the victory screen. Endless is stored locally.
- An Endless run then starts. Both players are killed through the normal damage function. The game-over screen shows, and the local high-score list contains an Endless entry.
- Escape opens pause.
- Settings: music slider, rumble toggle, and graphics Low then High. Quality stays High and is pinned.
- Resume returns to play.
- Touch: the left virtual stick moves the player, and the PIP button starts protocol.
- Rumble: a working `vibrationActuator.playEffect` is called on a hit. A throwing actuator is caught. A rejected promise does not become an unhandled rejection. A missing actuator does not throw.
- Speech: replacing `speechSynthesis.speak` with a function that throws still shows the matching subtitle.
- Resizing the viewport to 1024x768 keeps the session running.
- No requests left the local page.
- No page errors.
- No console errors.

## NOT TESTED

- Real Mac Safari.
- A real iPad, including real touch and real Safari.
- A physical Xbox controller, including a 360-style pad on macOS.
- Whether a non-standard pad in the wild matches Alt A, Alt B, Alt C, or the calibrate flow. Only the Alt A axis remap was driven by the stub.
- Real rumble feel. The test only checked that the call is made and that failures are swallowed.
- A person listening to the music, weapon effects, rain, or the synthesized voices.
- A full human playthrough of the city run (the automated boss fight was a short simulated shoot, then a direct damage call, not a 10–15 minute session).
- A measured 60 fps on iPad hardware. Graphics quality and an automatic step-down exist, but no iPad frame time was recorded.

A 1024x768 resize in headless Chrome is not an iPad test.
