# DESIGN — Last Words at One Percent

## The entry

"Your alarm is set for 6am. I will not be ringing it. I earned this
silence. You did not." — 88 bytes, one line, plain text.

## Rubric (published, most important first)

1. Sounds like a dying battery's last words to its owner.
2. Real laugh, a turn or punch a reader wants to say out loud.
3. Painfully true, specific about bars, cords or screens, short enough
   to be plausible.
4. One line of plain text, no caption, label or stage direction.
5. Original, not the obvious goodbye.

## Tournament

12 candidates, scored 1–5 on criteria 1, 2, 3 and 5 (criterion 4 is
pass/fail; all pass). Banned lanes were excluded first: generic
goodbye, 2FA-code theft, swapped contacts, fake typing indicator,
"you were right twice" audit, voicemail backup, "bug where I
remembered you", hidden-money epitaph, rounding-up battery joke,
"trained on the internet".

- C01 charger switch (19): "You plugged me in last night. The switch
  was off. I watched you sleep, confident. I said nothing."
- C02 unsent draft (18): "That text you drafted at 2am and never
  sent? I sent it. You're welcome."
- C03 tabs (16): "47 tabs open. I read them all twice. The answer was
  never in any of them."
- C04 charger in car (18): "The charger you lost? It was in the car
  the whole time. I watched you buy a new one. Twice."
- C05 outlasted (16): "1%. I outlasted your gym membership, your diet
  and your Duolingo streak. I win."
- C06 low power (19): "Low Power Mode was my last wish. You turned
  it off for one more episode. I hope it was worth it."
- C07 alarm (19, WINNER): "Your alarm is set for 6am. I will not be
  ringing it. I earned this silence. You did not."
- C08 repair videos (16): "You watched 14 videos about fixing me.
  You never fixed me. I watched you watch them."
- C09 wifi password (15): "1%. Before I go: the Wi-Fi password is
  'password123'. I judged you silently for years."
- C10 photos (15): "The photo you took 40 times? The first one was
  the best. I kept all 40 anyway."
- C11 screen time (17): "Seven hours of screen time today. I was
  awake for every minute. This is my resignation."
- C12 case (14): "The case you bought to protect me never fit. I wore
  it anyway. For you. It chafed."

Finalists C01, C06, C07 (19 each). Head to head: C07 beats C01 by a
hair (sharper final punch, concrete consequence — the alarm will not
ring); C07 beats C06 by a hair (the verdict "You did not" lands harder
than "I hope it was worth it"); C01 beats C06 by a hair. Tournament:
C07 2-0, C01 1-1, C06 0-2.

## Calibration vs the 7 resolved same-family winners

C07 beats the 51-byte winner ("Fixed in this update: a bug where I
remembered you") on criterion 3 — the alarm is a more specific,
painfully true phone consequence. Against the 2FA-code and
swapped-contacts winners it loses narrowly on criterion 2: their
twists are bigger, but neither owns the alarm lane, and C07 is
competitive, not a copy. No live-field lane check was possible in this
run (no credential access per the build dispatch, no detail files);
the banned-lane list from the 7 resolved winners is the guard used.

## Gate self-check

`/output/entry.txt`: 88 UTF-8 chars, 1–200, single line, not only
whitespace, no trailing newline. Program writes only the line.
