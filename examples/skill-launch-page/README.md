# Example run: what should a new skill's GitHub page contain at launch?

Start with [synthesis.md](synthesis.md), the answer. [plan.md](plan.md) has the question and the limits it was given.

Run on 2026-12-26 in Claude Code on Windows. All ten agents used Claude Sonnet 5.6. Two of them also started 33 small reader agents on Claude Haiku. [cost.md](cost.md) has the tokens and time for each agent.

## Before you read the topic files

These are the agents' files as they wrote them, mistakes included. The [first audit](5-audit.md) found three, and the synthesis doesn't use them:

- [File 1](1-popular-vs-ignored.md), line 97: 507 should be 502.
- [File 2](2-published-evidence.md), line 31: the study measured how popular a repo's topics are, not whether it has topic tags.
- [File 3](3-what-people-say.md), line 67: the comment it cites doesn't show that 0 stars is "not fatal".

The files also mention a `data/` folder. It isn't included. It holds copies of other people's pages and comments, the AI readers' raw answers and the scripts that collected the numbers.

They describe this repo as it was before the run, with a short README and no license.

## What else to know

- The skill also asks for separate research on each finalist before the red teams. This run went straight from the follow-ups to the red teams.
- The second audit quotes `synthesis.md` as it was before its fixes went in, so its line numbers no longer match. The numbered corrections it mentions went straight into `synthesis.md`.
- File 6 says the plain install command was not tested. An agent ran it later the same day and it worked. The questions the installer asks a person were not tested.
- Two links in the red team files (8 and 9) are part of a page template and lead nowhere.
