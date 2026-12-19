# The First Rule of Losing the Ball

**When a team loses the ball, should players press or run back? A free tool that answers it for any moment in 20 A-League matches, using SkillCorner tracking and body-pose data. The answer: press with two in midfield, get back everywhere else.**

Personal project, solo (Nov – Dec 2026). Entry for the SkillCorner x PySport Analytics Cup 2.0, submitted 19 Dec 2026.

- **Live tool:** https://shubhamtanna.github.io/first-rule/
- **Code (Python package, tests, notebook):** https://github.com/ShubhamTanna/first-rule
- **Video:** https://youtu.be/1lOk4QVbnIY

## What it does

- **Marginal Presser Value.** The moment the ball is lost, every defender gets a job (press, get back or out of play). The tool prices one more presser or one more player back, for each third of the pitch, in balls won back and box entries conceded.
- **Shape Gap.** In settled defence, it tries 80 one-defender moves and finds the one that cuts the danger of the next pass most.
- **Body-pose data.** Where the passer is looking lifts the model from 51% to 61% at naming the real receiver.

## What held up

- Middle third: a second presser wins the ball back about 4 more times per 100 turnovers on matches the model never saw.
- Attacking and own thirds: players getting back cut box entries.
- 61% of turnovers already had the right jobs; the most common miss is players out of the play who should have got back.
- Every test was written down before it ran; what failed was cut.

This folder holds the portfolio data only (`portfolio/`). The code, data loading and full evidence live in the code repository.

I chose the question, made the football and research decisions, and interpreted the results; I used AI assistants extensively to write and check the code under my direction.
