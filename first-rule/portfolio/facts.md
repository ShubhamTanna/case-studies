# facts.md: The First Rule of Losing the Ball

Every number the site may use, with its source in the code repo (github.com/ShubhamTanna/first-rule). If a number isn't here, it doesn't go on the site.

## Identity

- Title: The First Rule of Losing the Ball
- Subtitle: Pricing transition and positioning decisions with tracking and pose data
- Badge: Personal project · SkillCorner x PySport Analytics Cup 2.0 entry · solo · Nov – Dec 2026
- Status: submitted 19 Dec 2026; judging pending. Never say winner or finalist unless announced.
- Card line: "Built a free tool that tells a coach, for any moment in 20 A-League matches, whether his players should have pressed or run back, and what the right choice was worth."
- Card big number: "Press with 2 in midfield. Get back everywhere else."
- Links: live tool https://shubhamtanna.github.io/first-rule/ · repo https://github.com/ShubhamTanna/first-rule · video https://youtu.be/1lOk4QVbnIY · notebook https://colab.research.google.com/github/ShubhamTanna/first-rule/blob/main/notebooks/try_it.ipynb
- Attribution line (confirmed by Shubham): "I chose the question, made the football and research decisions, and interpreted the results; I used AI assistants extensively to write and check the code under my direction."

## Numbers and sources

| Fact | Value | Source |
| --- | --- | --- |
| Matches | 20 A-League 2024/25 | SkillCorner open data, pinned commit |
| Turnovers analysed | 2,696 | `src/firstrule/values.json` (n_turnovers) |
| Settled-defence moments | 8,090 | `docs/EVIDENCE.md` |
| Pose matches | 2 of 20 | `src/firstrule/pose.py` |
| Middle third, 2nd presser, balls won back per 100 | 10.6 [5.0, 16.2] full sample, p = 0.0002; about 4 on unseen matches | `values.json`, `held_out_size` |
| Attacking third, one more player back | 4.7 [1.2, 8.1] won back, p = 0.008; fewer box entries, p = 0.005 | `values.json` |
| Own third, one more player back | fewer box entries, p = 0.004; 6.4 [1.4, 11.5] fewer won back, p = 0.013 | `values.json` |
| Held-out size | 0.35× [0.12, 0.58] | `values.json` held_out_size (`scripts/check_effect_sizes.py`) |
| Already ideal | 61% of turnovers | site data |
| Own-third turnovers with players who should have got back | 83% | site data |
| Midfield turnovers short of a 2nd presser | 30% | site data |
| Shape Gap vs real outcomes | +1.01 box entries per 100 moments per SD [0.35, 1.67], p = 0.003 | `docs/checks.json` (`scripts/check_shape_gap_fair.py`) |
| Passer's head, receiver ranked first | 51% → 61% (60.8% vs 51.5%, 615 passes; 61.9% vs 50.2%, 664) | `src/firstrule/pose_values.json` |
| Example: Brisbane 25:38 | 3 out of the play sent back; about 5 more balls won back per 100 like it | live tool |
| Example: Brisbane low block 56:27 | one 3.5 m move cuts the danger 68% (0.012 → 0.004 xG) | `analyse_moment` |
| Example: Sydney v Adelaide 37:40 | F. Talladira moves 3.5 m, danger cut 65% | live tool |
| Tests | 12 pass | `tests/` |
| README | 968 words, 2 figures | `README.md` |

`chart-1.csv` values (3.7, 1.6, −2.2) are the full-sample estimates × 0.35: label them "on unseen matches".

## Wording rules

- Say "balls won back" and "box entries conceded", not "regains" or "xT".
- Box entries: direction only ("fewer box entries"), never a size.
- Never "proves", "every decision", "works live" or "opponents would react the same way".
- Method names: Marginal Presser Value (MPV) and Shape Gap.
- The ideal is a single-moment counterfactual judged against what really happened.

## What does not exist

- No result yet from the competition.
- No pose data beyond 2 matches; no other league.
- No log-loss or calibration figures for the Shape Gap models.
- No box-entry sizes confirmed on unseen matches.

## Files in this folder

- `lead.mp4` + `lead-poster.png`: animation of the three jobs at Brisbane's 25:38 turnover.
- `demo-screenshot.png`: the live tool on that turnover.
- `chart-1.csv`: balls won back per extra player, by third, on unseen matches.
- `table.csv`: what was tested, the result and whether it was kept.
- `screens/` + `screens.csv`: the "In action" gallery (6 items).
