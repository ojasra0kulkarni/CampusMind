# CampusMind

**Proactive student mental health early-warning system.**

Most university support systems are reactive: a student fails a class or stops
showing up, and only then does anyone notice. CampusMind flips that — it
watches behavioural signals a university already collects, scores how far a
student has drifted from *their own* normal, and triggers a proportional
response before a crisis, without waiting for the student to ask for help.

> Full design rationale, the research citations behind each behavioural
> dimension, and the pitch deck live in [`docs/SRS-CampusMind.pdf`](docs/SRS-CampusMind.pdf).

## How it works

Four stations, each student compared only against their own baseline — never
against the rest of the cohort:

1. **Data collection** — attendance %, campus gate logs, hostel check-in/out
   times, LMS login activity, semester CGPA. All sources a university already
   maintains; no new tracking infrastructure.
2. **Baseline building** — a personal "normal" per student, per dimension.
3. **Scoring** — a weighted Wellness Deviation Score (0–100) across five
   dimensions, plus a confidence check so a score only escalates when
   multiple independent signals agree:

   | Dimension | Signal | Weight |
   |---|---|---|
   | Attendance change | drop vs. personal average | 30% |
   | Academic performance | CGPA drop vs. previous semester | 25% |
   | Social isolation | reduced time in shared/campus spaces | 20% |
   | Sleep & routine disruption | irregularity in hostel check-in times | 15% |
   | Digital disengagement | drop in LMS/portal activity | 10% |

4. **Automated response** — routed by risk category, from a no-action /
   positive-reinforcement message at Category 0, up to an automatic
   mentor-meeting request, faculty notification and direct student outreach
   at Category 3 (High Risk). No clinical diagnosis is ever made — the system
   flags behavioural signals and connects a student to a human.

## Status

Design and research phase complete (SRS v1.0, April 2026) — the scoring
model is grounded in a two-source validation approach: a structured student
survey establishing ground truth on how behaviour actually changes under
stress, cross-checked against anonymized campus records to confirm the same
patterns hold in raw operational data.

**Next**: implementing the automated response layer as an
[n8n](https://n8n.io) workflow — routing risk-category events to mentor
notifications, calendar scheduling, and student check-in messaging.

## Team

Ojas Kulkarni, Thrinath Saragada — Lovely Professional University.
