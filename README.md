# PitchCall: offline pitch-calling page for iPhone (test version 1, 2026-12-09)

The coach taps a pitch (FB, CB...), then a location box. The iPhone's own voice says the call ("Fastball, away") into the Bluetooth earbud the catcher is wearing. One-tap "Plays" cover pickoffs, pitchouts and step offs. Every call is logged with the pitcher's name and time, and the log exports as CSV.

## Files
| File | What it does |
|---|---|
| index.html | The whole page |
| sw.js | Saves the page on the phone so it works with no signal |
| manifest.webmanifest, icon-*.png | Lets it go on the home screen like an app |

## Putting it on the iPhone
The offline save only works when the page is first loaded from a **https** web address. It does not work from a file. Steps:
1. Host the `webapp` folder somewhere with https. (Not done yet. AJ picks where.)
2. Open it in Safari → Share → **Add to Home Screen**.
3. Open it once from the home screen while online. After that it works in airplane mode.

## Game-day use
1. Pair the catcher's earbud with the coach's iPhone (Settings → Bluetooth).
2. Open PitchCall → tap the green **Tap to start audio** button. This is needed once each time the page opens, because iPhones only allow sound after a tap.
3. Type the pitcher's name at the top. The chip shows their pitch count. Plays don't count as pitches.
4. Tap a pitch, then a location. Or tap **No location**.
5. **Repeat** says the last call again. **Undo last** removes it from the log only, because it was already spoken.

## Setup tab
- Change the voice, speed, say each call once or twice, and add a word before every call (like "Ready").
- Edit any button and what it says. Put code words here if you want, for example FB says "Blue".
- **Keep earbuds awake** plays a near-silent hiss so the earbud doesn't go to sleep between pitches and cut off the first word. On by default.

## Range tab
The phone says "Test 1, Test 2..." every few seconds. Walk the catcher in full gear around the plate. Any number the catcher misses means a dead spot. **Do this before relying on it.**

## Known limits
- If the screen locks or you switch apps, the sound can stop. The page asks the phone to keep the screen on, but that needs a recent iOS.
- One iPhone sends sound to one Bluetooth headset at a time. Sending to both catcher and pitcher (now legal in 2027) needs AirPods Audio Sharing or a dual-output Bluetooth transmitter.
- In the iOS voice list, voices marked "needs internet" won't work at the field. Pick one without that mark.
- Checked on the PC only, in Chrome on a phone-sized screen. Calls spoken, log, plays, pitch count: OK. Not tried on a real iPhone or earbuds yet.
