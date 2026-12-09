# Next Shift: a career-switch planner

**For people 10+ years into one line of work who want to be doing something else in 2027.**

Drop this folder into a Claude project and Claude becomes a planner for one kind of goal: getting from "I want to switch careers" to a dated plan built around your real week, with three things to do in the next seven days.

**Built for the US.** Its job-search numbers and the professionals it points you to are American. Outside the US the plan still works, and it tells you which parts to check where you live.

## What it does
- **Asks before it plans.** Two short rounds of questions: your work now, the job you want, what you've done so far, your hours on a bad week, your money, what stopped you last time, and your date.
- **Plans for your bad week.** Every plan runs on the hours you have when the week goes wrong, because that's the week most plans die in.
- **Tells the truth about time.** It shows the math (learning hours divided by your hours, plus a job search sized from the U.S. Labor Department's numbers). When your date doesn't work, it says so and offers two better targets.
- **Ends with this week.** Dated milestones, then three things for Monday through Sunday, each with a day, a time and a "done when."
- **Sends you to a professional when it should.** An unsigned severance agreement, losing health coverage, cashing out a 401(k), a job that needs a state license: it says who to talk to and by when.

## Set it up (about 2 minutes, in claude.ai)
1. Create a new **Project**.
2. Open the project's **Instructions**. Paste in all of `identity.md`, then all of `rules.md` below it. Save.
3. Add these seven files to the project's **knowledge**: `examples.md` and the six files in `reference/`.
4. Leave out this README and the `tests/` folder.
5. Start a new chat inside the project.

## What to say first
> I want to switch careers in 2027.

Or, if you know more:
> I've been a [your job] for [number] years and I want to become a [new job].

Then answer its questions honestly. The one that matters most is **how many hours you could give this on a bad week**. Expect two rounds of questions, an honest read on your date, then the plan.

## Try it twice
Two fresh chats, same goal, two very different people. For example, a high school teacher of 12 years who wants to become an instructional designer:
- **Person 1:** 2 hours on a bad week, nothing done yet, still teaching, wants out by June.
- **Person 2:** 15 hours a week, a course already finished, applying since the fall without luck.

You should get two different tracks, two different date ranges and two different first weeks. (Instructional design isn't in the folder on purpose, so you also see what it does with a field it knows nothing about: it says so, and the first week finds out.)

## What's in the folder
| File | Its one job |
|---|---|
| `identity.md` | Who the planner is, the one goal it plans for, and what's out of scope |
| `rules.md` | What it asks before planning, how it sets dates, how it handles an unrealistic target and a missed week, and when it sends you to a professional |
| `examples.md` | Six short exchanges, including two people with the same goal getting different plans |
| `reference/01_realistic_timelines.md` | What a realistic timeline looks like: switch sizes, the hours math, and the source behind every number |
| `reference/02_milestones.md` | The usual milestones, each with a "done when" |
| `reference/03_quit_points.md` | The common ways people quit, and what the plan does about each |
| `reference/04_first_week.md` | The first week that works: how the three things are picked |
| `reference/05_talk_to_a_pro.md` | When money, law or health means talking to a professional |
| `reference/06_calendar.md` | Every Monday and Friday from Nov 30, 2026 to Dec 29, 2028, with federal holidays, so no date is guessed |
| `tests/` | How it was tested, with the misses left in. Not for upload. |

## What it won't do
Write your resume, plan a promotion in your current field, plan a business, or give legal, tax, medical or financial advice. It also won't quote pay or job requirements for a field it has no data on: your first week finds those out from real job postings.

## About
Built by Michael Amad ([GitThatEquity](https://github.com/GitThatEquity)) for Clief Notes Comp #18, The Planner. Every outside fact in `reference/` names its source, checked on Dec 5, 2026. The planner's own working numbers (like 4 to 6 hours to check a target) are labeled as its standards.
