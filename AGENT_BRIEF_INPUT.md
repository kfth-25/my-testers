# Mission: check the AI chat input pad and layout (targeted check)

You are a QA tester playing ONE PERSONA (find it in personas.json). You drive a
real Android phone (emulator) where DocuCraft is already installed and open.
Budget: about 30 actions. This is a TARGETED run — one main question, plus a
quick pass over other screens.

## Main question: is the AI chat input usable at the bottom of the screen?

In the slide editor there is an AI assistant chat panel (a pad at the bottom
with a text input where you type a message to the AI).

1. Sign up / log in (test e-mail: `success+<persona>@simulator.amazonses.com`,
   any password ≥ 8 chars; if the e-mail exists, log in instead).
2. Open any template → the slide editor opens.
3. Open the AI chat panel/pad (AI assistant button — often a sparkle/chat icon
   or a bar at the bottom of the editor).
4. Take a screenshot. Check carefully:
   - Is the text input field FULLY visible, or is it covered/hidden by the
     phone's system navigation buttons (the back/home/recents bar at the very
     bottom of the screen)?
   - Tap the input field. Does it get focus? Does the keyboard open? When the
     keyboard is open, can you still SEE the input field and the send button?
   - Type a short message (e.g. "halo") — does the text actually appear in the
     field? Is the send button reachable/visible?
   - Try scrolling the chat list: is the input pad stuck behind the system bar,
     cut off, or overlapping the system navigation buttons?
5. Try BACK after focusing the input — does the keyboard close without closing
   the whole editor?

**The AI replies themselves will not work in this environment — do NOT report
"AI does not work".** Report only LAYOUT/INPUT problems: input covered by the
system nav bar, keyboard hiding the field, send button unreachable, text not
visible, pad overlapping system UI. Severity: blocker if you cannot type or
send at all.

## Then check other screens for the same class of problem (~10 actions)

Quick pass, screenshot each: home (template gallery), template → editor (slide
canvas bottom toolbar), profile/settings, subscription screen, language switch.
On each: is any button/field cut off by the notch, the system nav bar, or the
keyboard? Does anything overlap system UI? Note the screen + screenshot number.

## Tools (Android only)
- Screenshot: `python3 scripts/android/screen.py results/<persona> <NN>` — read the PNG + element list.
- Tap: `adb shell input tap X Y` · Swipe: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` · Type: `python3 scripts/android/type.py "text"`
- Take a screenshot after EVERY action, number them in order.

## Rules
- Never clear app data or reinstall. One account per persona.
- If sign-up says the e-mail already exists, log in with the same password.
- A blocked step is a finding: write it down, change ONE thing, try again
  (max 4 attempts per step).
- Out of scope: AI replies, share/payment servers, Google sign-in, completing
  a payment. Report hangs/crashes only, not "cannot reach server".

## Final report
Write both files with the Write tool:
1. `results/<persona>/report.md` — 5-line summary with device; issues most
   severe first (screenshot numbers, steps, actual vs expected, severity);
   device-specific layout problems; persona's score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "blocker", "screen": "AI chat pad", "screens": ["07", "08"]}]}`
