# Kill Switch test report

Headless Chromium and headless WebKit, driven by Playwright against the built file. The page was served locally. The game makes no network requests. Gamepad input was a scripted stand-in for `navigator.getGamepads`. The pad probes do not dispatch `gamepadconnected`.

55 checks ran. 0 failed.

## PASS

- Boot, title, Easy, character select, and deploy with no console errors and no page errors.
- Endless starts locked, then unlocks after the boss and is stored locally.
- Standard-mapping stub: left stick moves, right stick fires, LB runs Pip protocol.
- Alt A layout with an empty mapping string still aims on the remapped axis.
- Keyboard W moves. Escape pauses. Settings change music, rumble, and graphics. Resume returns to play.
- Second pad Start drops in another squadmate and drone.
- Salvage is picked up and Field Repair spends it.
- SYNOD spawns, takes rifle damage, and the rest of its health goes through the normal damage path. Stepping on the switch opens victory.
- Endless saves a high score when the squad is killed through the normal damage path.
- Touch stick moves and the PIP button starts protocol.
- Rumble is called, and a throwing actuator, a rejected promise, and a missing actuator do not throw.
- Speech that throws still shows the subtitle.
- Resize to 1024x768 keeps the session running.
- No requests left the local page.

Chromium and WebKit each also passed:

- Empty mapping, pad only at index 1, `connected` omitted, no connect event. X (button 2) leaves the audio prompt.
- Toast names the controller. The diagnostics line includes the id and empty mapping.
- D-pad moves the title highlight. A activates the focused menu button.
- That pad's left stick moves in play.
- A saved Alt A layout does not override a pad whose mapping is `standard` (status says `standard-forced`).
- Buttons reported as plain numbers (button 2 = 1) wake the prompt, and the live line shows `buttons: 2`.
- A trigger value on axis 5 counts as fire. A stick value on axis 4 is used when axes 2 and 3 are idle.
- The pad stays hidden until a keypress, then the live line names it, and the next button press leaves the prompt.
- A pad whose `buttons` getter throws is shown as `Input error: button read: buttons exploded` and does not kill the page.

## NOT TESTED

- A physical Xbox controller, including the owner's Bluetooth pad on a MacBook Air.
- Real Mac Safari. WebKit here is Playwright's headless WebKit, not Safari on macOS.
- Real Chrome on macOS. Chromium here is headless Linux Chrome.
- Opening the file directly from disk on that Mac (`file://`). The status line reports when `getGamepads` is missing or the page is not a secure context, but that Mac was not used.
- A real iPad, real rumble, a person listening to the audio, a full human playthrough, and 60 fps on iPad hardware.
