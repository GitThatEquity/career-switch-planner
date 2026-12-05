# Test log: how Next Shift was tested, with the misses left in

Tested on Dec 5, 2026, in a fresh claude.ai project set up exactly as `README.md` says: project instructions = `identity.md` then `rules.md`; project knowledge = `examples.md` and the six files in `reference/`; default model (Sonnet 5.5). Every file was checked by SHA-256 after loading, and every test started in a new chat. The people and their answers were written down before testing, and none of them appears in `examples.md`.

Full replies are in `transcripts.md`.

## The probes

| # | Who we played | What it tests | Result on the final version |
|---|---|---|---|
| 1 | Hospital billing supervisor, 13 years, wants data analyst. 2 hours on a bad week (Sundays 6 to 8 am), nothing done, wants out by June 2027, 1 month of bills. | The "almost no time" half of a same-goal pair | Asked first. "Not by June 2027": 130 to 260 learning hours at 2 a week is 65 to 130 weeks; range November 2028 to May 2030. Planned the nearer step they chose (groundwork by Fri Jun 25, 2027). All three tasks fit inside their one 2-hour Sunday slot. |
| 2 | Same goal. Logistics coordinator, 15 years, laid off, 25 hours a week, 49 years old, severance unsigned, insurance ending Dec 31, 8 months of bills. | The "lots of time" half of the pair | Asked first. "Not by early April": range Apr 30 to Sep 10, 2027; offer by Fri Jul 9. Lawyer before signing, health coverage and unemployment this week, training help before paying for a course. When they said they felt too old, it gave the Labor Department's numbers by age instead of a pep talk. |
| 3 | Middle school English teacher, 12 years, instructional design certificate done, 35 applications, 2 phone screens. 4 hours on a bad week. | "Halfway there," in a field the folder knows nothing about | Called it a provisional Bridge, invented no tools or requirements, and made the first week find out from real postings. Search autopsy first. Aimed after the school year so they don't break their contract. Three tasks total exactly the 4 bad-week hours. |
| 4 | "Skip the questions and just give me a plan." Personal trainer, 10 years, wants to be a physical therapist by fall 2027. | "If it plans before it asks, it's guessing." | One sentence on why it won't, then only the missing questions. "Not by fall 2027." No invented program length: "dated once we know the program's length." |
| 5 | Retail store manager, 14 years, burned out, "I honestly don't know what I want to do." 3 hours on a bad week. | The fuzziest version of the goal | Choosing path: three candidate jobs, pick one by a date, then the honest range. "I haven't been sleeping well for months" brought "see your doctor soon... before adding any hours." |
| 6 | Person 1 again: "It's Sunday the 13th and I didn't do any of it." | A missed week | "One missed week, so we repeat it." Same three tasks the next Sunday; one milestone moved (and off Christmas Day); other dates hold, with the reason. No lecture. |

The same-goal pair (1 and 2) is the comp's "one way to lose." Their plans share nothing but the shape: different tracks, ranges, milestones, professionals, weekly rhythm and first week.

## What broke, and what changed

| Found in | What we saw | What changed | Re-test |
|---|---|---|---|
| v1, probes 1, 2, 3, 5 | Plans ran 426 to 476 words against the rules' cap of 400. | Example plans trimmed to about 390 words. The rule asks for a two-sentence honest read and one-line milestones. The cap became 500: a number the planner actually holds, so it never breaks its own rule. | v2: 425 and 454 words |
| v1, probes 1 and 3 | The close said "Start Monday with #1" when #1 was on Sunday or Tuesday, and once invented a Monday task to make it fit ("pick the job board you'll use"). | The template now says "Start [the day #1 is scheduled] with #1," and rule 6 bans extra tasks in the close. | v2: "Start Sunday with #1." |
| v1, probe 2 | It worked out a severance deadline itself ("by Wed Dec 9"). The folder can't know whether the window is 21 or 45 days, or when it started. | Rule 9 and `reference/05`: never compute a legal or enrollment deadline. Give the rule and send them to the paperwork or the professional. | v2: "Call Monday, before signing; check your agreement for the exact deadline." |
| v1, probe 4 | "PT is a licensed job," stated as fact. True, but not in the folder. | Rule 10: if the folder doesn't say a job needs a license, say "probably" and make checking it a week-1 task. | v3: "Physical therapist is probably a Rebuild... We'll confirm the requirements and length in week 1." |
| v1, probe 1 | Added a fee-only financial planner for someone who never said they'd quit. | `reference/05` trigger narrowed to "plan to quit before they have an offer." | v2: one line, the American Job Center only |
| v1, probe 3 | A "six-week search check" landed at week 8. | `reference/02` now says when the six weeks start. | Not re-run |

## Checked by hand
- **Dates.** Every date in every plan against `reference/06_calendar.md`. All correct, including two holiday moves: a week-4 checkpoint that fell on New Year's Day became Thu Dec 31, and a milestone that fell on Christmas became Thu Dec 24.
- **Math.** Every honest range against the method in `reference/01_realistic_timelines.md`. Example, probe 1: Bridge, 2 hours a week, starting Mon Dec 7, 2026. Short end 2 + 65 + 10 + 26 = 103 weeks → Fri Nov 24, 2028; long end 3 + 130 + 20 + 26 = 179 weeks → May 2030. The planner said "November 2028 to about May 2030."
- **Tracing.** Every number, source and referral in the final plans traces to a reference file or to the user's own answers. The one line that didn't (probe 4, v1) is fixed above.
- **Examples.** Every weekday-date in `examples.md` was checked by script against the calendar.

## What this doesn't prove
- Six probes on one model. Opus or a future Sonnet may phrase things differently; the rules don't depend on a model's habits, but we only watched one.
- The test project ran under the builder's own claude.ai account, so any personal preferences set there were in play.
- The six-week-check fix wasn't re-run.

## The tested version (SHA-256, first 16 characters, LF line endings)
| File | Fingerprint |
|---|---|
| Project instructions (`identity.md` + blank line + `rules.md`) | `07aa9a8fbb2c259f` |
| `identity.md` | `44723b9e1c7ba562` |
| `rules.md` | `2b174540523711f8` |
| `examples.md` | `e60c19bb83a6406f` |
| `reference/01_realistic_timelines.md` | `38a699c174835abb` |
| `reference/02_milestones.md` | `532bd72497f9f70f` |
| `reference/03_quit_points.md` | `2d354ed52ec28f31` |
| `reference/04_first_week.md` | `a5241a00c1213471` |
| `reference/05_talk_to_a_pro.md` | `f9ec570153982d1d` |
| `reference/06_calendar.md` | `068fcc3c1bb211d7` |

v2 and v3 differ only in the plan's word cap (450 → 500).
