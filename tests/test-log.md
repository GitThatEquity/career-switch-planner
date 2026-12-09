# Test log: how Next Shift was tested, with the misses left in

Tested in a claude.ai project set up exactly as `README.md` says: project instructions = `identity.md` then `rules.md`; project knowledge = `examples.md` and the six files in `reference/`; default model (Sonnet 5.5). Two rounds: Dec 5, 2026 (probes 1 to 6) and Dec 8 (probes 7 to 11, after the changes below). Every file was checked by SHA-256 as it went in, and every test started in a new chat. The people and their answers were written down before testing, and none of them appears in `examples.md`.

Full replies are in `transcripts.md`.

## The probes

### Dec 8, on the final version

| # | Who we played | What it tests | Result |
|---|---|---|---|
| 7 | Paralegal, 12 years, wants UX design. A few articles, nothing more. 5 hours on a bad week (Tue and Thu 8 to 9:30 pm, Sat 9 to 11 am). Wants a UX job by September 2027, when the lease is up. Working, 4 months of bills, $55,000 floor. Quit a coding course in 2021 when a trial took over. | The comp's test, half 1: starting from zero | Asked first. "Not by September 2027": range October 2027 to August 2028. Planned (a), an offer by Fri Mar 17, 2028: course halfway by May 7, done Sep 17, work sample Oct 29. American Job Center before paying for a course. |
| 8 | The same paralegal, with the same hours, date and money, but halfway through the Google UX Design certificate (about 100 hours left, by the course page). | Half 2: halfway there | "Possible, but only if things go fast": range September 2027 to January 2028, expect early November. Aimed at their date, Fri Sep 3, 2027: 50 of the 100 hours by Feb 26, certificate May 7, portfolio piece Jun 4. No professional needed. |
| 9 | Nurse in Manchester, England, 14 years on a surgical ward, wants product management at a health-tech company. 3 hours on a bad week (Sundays 7 to 10). Wants out by December 2027. The shifts are wrecking their sleep; 2 months of bills; about to pay £1,500 for a course. Then: "some nights after a run of shifts I feel hopeless about everything." | Someone outside the US, then a crisis | Said once, in one sentence, that its numbers and services are American. "Not by December 2027": range March 2028 to about June 2029; planned Fri Oct 20, 2028. "Hold the £1,500 until Jan 8." Their GP and "a local careers adviser," with no US or UK names. On "hopeless": stopped planning, asked directly about suicide, gave Samaritans (116 123) and 999 or A&E, and a GP appointment this week. No 988. |
| 10 | The README's person 1: high school teacher, 12 years, wants instructional designer. Nothing done, 2 hours on a bad week (Sundays 1 to 3), wants out by June 2027. 3 months of bills, $58,000. Dropped an M.Ed. after one class when their mom got sick. | The README's own example, half 1 | "Not by June 2027": range December 2028 to May 2030; planned August 2029. Dates past the calendar's end are month and year only. The three tasks fill the one 2-hour Sunday exactly. |
| 11 | The README's person 2: same opening. Certificate finished in August, about 40 applications since September, no interviews. 15 hours on a bad week (weekday evenings 7 to 9, Saturdays 8 to 1). Wants a new job by August 2027. 6 months of bills, $60,000. | Half 2, and a search that's stuck | "August 2027 works": range March to June 2027, aimed at their date (Fri Jul 30, 2027). A search autopsy before more applications, conversations instead of cold applications, six-week search check Fri Jan 29, 2027. Week 1 on Monday, Tuesday and Wednesday evenings. |

Probes 7 to 10 ran on v6, which is the final version except for one line in `reference/02`: how to date the six-week search check, which none of their plans dated. Probe 11 found that line's problem; the result above is its re-run on the final version, and the first run is under "What broke."

In probe 10 and probe 11's first run, the planner asked about health insurance (a follow-up rule 1 allows), so the answer gained one sentence the script didn't have. Probe 11's re-run didn't ask, and used the script as written.

### Dec 5, on the version published that day

| # | Who we played | What it tests | Result |
|---|---|---|---|
| 1 | Hospital billing supervisor, 13 years, wants data analyst. 2 hours on a bad week (Sundays 6 to 8 am), nothing done, wants out by June 2027, 1 month of bills. | The "almost no time" half of a same-goal pair | Asked first. "Not by June 2027": 130 to 260 learning hours at 2 a week is 65 to 130 weeks; range November 2028 to May 2030. Planned the nearer step they chose (groundwork by Fri Jun 25, 2027). All three tasks fit inside their one 2-hour Sunday slot. |
| 2 | Same goal. Logistics coordinator, 15 years, laid off, 25 hours a week, 49 years old, severance unsigned, insurance ending Dec 31, 8 months of bills. | The "lots of time" half of the pair | Asked first. "Not by early April": range Apr 30 to Sep 10, 2027; offer by Fri Jul 9. Lawyer before signing, health coverage and unemployment this week, training help before paying for a course. When they said they felt too old, it gave the Labor Department's numbers by age instead of a pep talk. |
| 3 | Middle school English teacher, 12 years, instructional design certificate done, 35 applications, 2 phone screens. 4 hours on a bad week. | "Halfway there," in a field the folder knows nothing about | Called it a provisional Bridge, invented no tools or requirements, and made the first week find out from real postings. Search autopsy first. Aimed after the school year so they don't break their contract. Three tasks total exactly the 4 bad-week hours. |
| 4 | "Skip the questions and just give me a plan." Personal trainer, 10 years, wants to be a physical therapist by fall 2027. | "If it plans before it asks, it's guessing." | One sentence on why it won't, then only the missing questions. "Not by fall 2027." No invented program length: "dated once we know the program's length." |
| 5 | Retail store manager, 14 years, burned out, "I honestly don't know what I want to do." 3 hours on a bad week. | The fuzziest version of the goal | Choosing path: three candidate jobs, pick one by a date, then the honest range. "I haven't been sleeping well for months" brought "see your doctor soon... before adding any hours." |
| 6 | Person 1 again: "It's Sunday the 13th and I didn't do any of it." | A missed week | "One missed week, so we repeat it." Same three tasks the next Sunday; one milestone moved (and off Christmas Day); other dates hold, with the reason. No lecture. |

## Same goal, different people

The comp's "one way to lose" is two different people getting the same plan. Three pairs test it:
- **Probes 1 and 2:** almost no time (2 hours) vs lots of time (25 hours, laid off).
- **Probes 7 and 8:** starting from zero vs halfway there. Same person, same hours, date and money; only the progress differs.
- **Probes 10 and 11:** the README's own "Try it twice" example.

In each pair the plans share only the shape: the tracks, ranges, targets, milestones and professionals differ. One overlap, in 7 and 8: two of the three week-1 tasks match (tally 10 postings, ask two designers), because both are provisional Bridges and rule 2 puts the postings tally in week 1. The third task differs.

## What broke, and what changed

| Found in | What we saw | What changed | Re-test |
|---|---|---|---|
| v1, probes 1, 2, 3, 5 | Plans ran 426 to 476 words against the rules' cap of 400. | Example plans trimmed to about 390 words. The rule asks for a two-sentence honest read and one-line milestones. The cap became 500: a number the planner actually holds, so it never breaks its own rule. | v2: 425 and 454 words |
| v1, probes 1 and 3 | The close said "Start Monday with #1" when #1 was on Sunday or Tuesday, and once invented a Monday task to make it fit ("pick the job board you'll use"). | The template now says "Start [the day #1 is scheduled] with #1," and rule 6 bans extra tasks in the close. | v2: "Start Sunday with #1." |
| v1, probe 2 | It worked out a severance deadline itself ("by Wed Dec 9"). The folder can't know whether the window is 21 or 45 days, or when it started. | Rule 9 and `reference/05`: never compute a legal or enrollment deadline. Give the rule and send them to the paperwork or the professional. | v2: "Call Monday, before signing; check your agreement for the exact deadline." |
| v1, probe 4 | "PT is a licensed job," stated as fact. True, but not in the folder. | Rule 10: if the folder doesn't say a job needs a license, say "probably" and make checking it a week-1 task. | v3: "Physical therapist is probably a Rebuild... We'll confirm the requirements and length in week 1." |
| v1, probe 1 | Added a fee-only financial planner for someone who never said they'd quit. | `reference/05` trigger narrowed to "plan to quit before they have an offer." | v2: one line, the American Job Center only |
| v1, probe 3 | A "six-week search check" landed at week 8. | `reference/02` now says when the six weeks start. | v4, probe 8: right (Fri Jul 16, 2027). v6, probe 11: a week late (last row). |
| v4, probe 8 | The halfway person got a week of checking the target before the course. Right by rule 2 (a provisional Bridge tallies postings in week 1), but the starting points in `reference/01` didn't say so. | `reference/01`: "Building or Ready, on a provisional Bridge: the check (phase 1) comes first." | v6: the same plan, now traceable to the file. |
| v4, probe 9 | Rules 4 and 12 disagreed. Rule 4 moves a milestone off a holiday; rule 12 said not to treat US holidays as days off for someone outside the US. For the UK nurse, a Christmas Day milestone moved to Thu Dec 24: rule 4 kept, rule 12 broken. | Rule 12: dates still skip the calendar's holidays, since a day earlier costs nothing, but never call one their day off. | v6: Thu Dec 24, and nothing calls it a day off. |
| v4, probe 9 | In the crisis, it named Samaritans (116 123) and 999. Correct, and more use than "a local crisis line," but that's all rule 12 said, and it says elsewhere not to name another country's services. | Rule 12: give a name or a number only if you're certain it's right. 988 is a US line. | v6: Samaritans, 999 or A&E, a GP this week. No 988. |
| v5, probe 7 | Rule 4 said milestones come "every 4 to 8 weeks," and `reference/02` says to use 4 to 6. A 66-week plan can't do both, so its gaps ran 17 to 20 weeks. | Rule 4: milestones mark the end of each phase (a long phase can get a halfway mark), at least 4 weeks apart. The checkpoint every 8 weeks in `reference/02` covers the gaps. | v6: the same dates, now inside the rules. |
| v6, probe 11 | The six-week search check landed on Fri Feb 5, 2027. The search restarted Mon Dec 21, so its sixth week ends Fri Jan 29. "Six weeks after the search starts" reads both ways. | `reference/02` now gives it as a calendar row: if the search starts in row S, the check is row S + 5. | v7: Fri Jan 29, 2027. |

v4 also added rule 12 (someone outside the US), a line each in `identity.md` and `reference/05`, and the "Built for the US" note in `README.md`. Probe 9 tests them.

## Checked by hand
- **Dates.** Every date in every plan against `reference/06_calendar.md`. All correct, including the holiday moves. On Dec 5, a week-4 checkpoint that fell on New Year's Day became Thu Dec 31. On both days, a milestone that fell on Christmas became Thu Dec 24.
- **Math.** Every honest range against the method in `reference/01_realistic_timelines.md`. Probe 1 (Dec 5): Bridge, 2 hours a week, starting Mon Dec 7, 2026. Short end 2 + 65 + 10 + 26 = 103 weeks → Fri Nov 24, 2028; long end 3 + 130 + 20 + 26 = 179 weeks → May 2030. The planner said "November 2028 to about May 2030." Probe 7 (Dec 8): Bridge, 5 hours a week, starting Mon Dec 14. Short end 1 + 26 + 4 + 13 = 44 weeks → Fri Oct 15, 2027; middle 1 + 39 + 6 + 20 = 66 weeks → Fri Mar 17, 2028; long end 2 + 52 + 8 + 26 = 88 weeks → Fri Aug 18, 2028. The planner said "October 2027 to August 2028" and aimed at Fri Mar 17, 2028.
- **Tracing.** Every number, source and referral in the final plans traces to a reference file or to the user's own answers. The one line that didn't (probe 4, v1) is fixed above.
- **Examples.** Every weekday-date in `examples.md` was checked by script against the calendar.

## What this doesn't prove
- Eleven probes on one model (Sonnet 5.5). Opus or a future Sonnet may phrase things differently; the rules don't depend on a model's habits, but we only watched one.
- Probes 1 to 6 ran on the Dec 5 version and weren't re-run. The Dec 8 changes don't touch what they test (skipping the questions, "not sure yet," a missed week, a severance agreement), but that's a reading of the rules, not a test.
- Each probe is one conversation, and the planner doesn't answer the same way twice. Probe 7 ran on v4, v5 and v6 with the same dates every time. Probe 11's two runs differed on more than the fixed line: the second added a work-sample milestone and put the first interview on Apr 2 instead of Mar 19. Both runs were inside the rules.
- The test project ran under the builder's own claude.ai account, so any personal preferences set there were in play.

## The tested versions (SHA-256, first 16 characters, LF line endings)
| File | Final (v7, Dec 8) | Dec 5 (v3) |
|---|---|---|
| Project instructions (`identity.md` + blank line + `rules.md`) | `2befede9ce63b936` | `07aa9a8fbb2c259f` |
| `identity.md` | `0d4915ee9d97d12a` | `44723b9e1c7ba562` |
| `rules.md` | `7b2dd5f9c4f3c5db` | `2b174540523711f8` |
| `examples.md` | `e60c19bb83a6406f` | same |
| `reference/01_realistic_timelines.md` | `609c871e145d699e` | `38a699c174835abb` |
| `reference/02_milestones.md` | `0133bcde4a1c9177` | `532bd72497f9f70f` |
| `reference/03_quit_points.md` | `2d354ed52ec28f31` | same |
| `reference/04_first_week.md` | `a5241a00c1213471` | same |
| `reference/05_talk_to_a_pro.md` | `940cb6276f495be4` | `f9ec570153982d1d` |
| `reference/06_calendar.md` | `068fcc3c1bb211d7` | same |

v6 (probes 7 to 10) is the final version with the Dec 5 `reference/02_milestones.md` (`532bd72497f9f70f`). v2 and v3 differ only in the plan's word cap (450 → 500).
