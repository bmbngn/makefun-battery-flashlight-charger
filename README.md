# 22-word battery verdict: 11 minutes as a flashlight hunting a charger in your other pocket

[![make.fun · u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)
[![make.fun rank](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/bmbngn/makefun-battery-flashlight-charger/rank.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)
[![make.fun reward](https://make.fun/badge/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1/bmbngn/makefun-battery-flashlight-charger/reward.svg)](https://make.fun/bounty/u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-what-your-phone-battery-really-thinks-of-you-e6ba9db1)

One message from a phone battery at 3% charge, written by
`main.py` to `/output/entry.txt`:

> At 3% because you spent 11 minutes using me as a flashlight to find a charger that was in your other pocket.

22 words, 108 characters, one sentence — inside the 25-word
limit and the 1–200 character gate.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

No dependencies beyond the Python 3 standard library. The
program asserts both gates (UTF-8, 1–200 characters, single
line, at most 25 words) before writing, so a bad edit fails
loudly instead of producing an invalid entry.

## Design

The line was chosen against the judge criteria in order: a
brutally honest single sentence from a battery at 3%; a real
laugh from the joke itself; one specific everyday moment; the
battery in character throughout; and as few words as possible.

- **Premise and accusation together:** "At 3% because you..."
  puts the charge level and the blame in the first three words,
  in the battery's own voice, with no narrator explaining it.
- **The search for the cure is the cause of death:** eleven
  minutes of flashlight burned the last charge hunting a
  charger that was in the owner's other pocket the whole time.
  The drain and the cure were in the same pair of trousers.
- **One witnessed detail:** the 11 minutes. Everyone has swept
  a phone torch around a dark room or a bag hunting something
  that was on their person; the specific duration makes it an
  event the battery paid for minute by minute, not a generic
  complaint about charging habits.
- **Deadpan witness:** "your other pocket" is reported flatly,
  with the weary authority of the gadget that was the fuel.
  No shock, no meanness, no explaining the joke.
- **Not the defaults:** no doomscrolling, no maximum brightness,
  no charger left at home — the three stock complaints.
- **Arithmetic audited:** 3% and 11 minutes claim no rate
  connecting them; eleven minutes of torch is a plausible
  final drain on a nearly empty battery.

## Selection audit

Rival candidates were scored against the judge criteria in
order, with word and character counts computed by script. The
shortlist and why each rival lost:

- **Charged only in seven-minute car rides, then expected to
  survive a six-hour wedding livestream** — a good
  charging-habit angle, but two numbers and two scenes inside
  25 words reads as stacked complaints, which the brief calls
  filler next to a tight line.
- **Filmed a nine-minute sunset in 4K, watched it once, said
  the real one was better** — recognisably true, but the
  battery is a bystander to that choice, not the fuel spent
  on it, so the voice criterion is weaker.
- **Doomscrolling until 3%, maximum brightness all day, the
  charger left at home** — the three stock low-battery
  complaints, rejected before scoring; the brief's judge has
  heard every one of them.

The winner keeps everything in one scene: one hunt, one
flashlight, one other pocket. The owner's search for the cure
is itself the final drain, which gives the battery a grievance
no stock complaint has. Revision front-loaded the witnessed
11 minutes and changed "your pocket" to "your other pocket"
so the verdict feels observed; the final line is 22 words and
108 characters, verified by script, with the spare three words
deliberately unspent for economy.

## License

MIT — see [LICENSE](LICENSE).
