> A is the answer from one agent asked once ([answer.md](answer.md)). B is the synthesis from the rounds, as it stood before the fixes this verdict led to, and without its pointers to the topic files. The judge was not told which was which.

# Judgment of A and B (checked 2026-12-26)

## 1. The claims that would most change what the person does

### A: 8 right, 0 wrong, 0 unchecked

| # | Claim | Result | Source |
|---|---|---|---|
| 1 | With no custom image, a shared repo link shows basic repo info and the owner's avatar | Right | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview |
| 2 | `npx skills add owner/repo` installs into several agents and needs Node 22.20 or later | Right (also ran it with --list) | https://github.com/vercel-labs/skills |
| 3 | Manual folders `~/.claude/skills/<name>/` with `/<name>`, and `$HOME/.agents/skills` with `$` | Right | https://code.claude.com/docs/en/skills.md and https://learn.chatgpt.com/docs/build-skills.md |
| 4 | With no license, others may not reproduce, distribute or adapt | Right | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository |
| 5 | Non-Premium link posts had median zero engagement since March 2025, Premium about 0.28% | Right as Buffer's data (0.28% is stated as of August 2025) | https://buffer.com/resources/links-on-x/ |
| 6 | Tweet bursts add about 7% stars over three days; median 9; contributors' bursts 38% lower; more original tweets help | Right | https://cmustrudel.github.io/papers/fang2022twitter.pdf |
| 7 | X's then head of product denied a link penalty and advised putting the link in the post | Right (secondary report; that person left the role in August 2026, and "then" covers it) | https://roboin.io/article/en/2026/04/13/x-denies-link-deboost-recommends-in-post-links/ and https://thenextweb.com/news/nikita-bier-steps-down-x-head-of-product |
| 8 | Anthropic's guide says to compare against a run without the skill | Right (it says this for building the skill, not for a README) | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices |

Outside the eight: A dates the X ranking code's last update 2026-10-26. The public commits run to 2026-12-24, so that date is wrong (https://github.com/xai-org/x-algorithm). Snyk, the two star counts, the fake star finding and the 791 developer survey all checked out.

### B: 3 right, 1 wrong, 4 could not check

| # | Claim | Result | Source |
|---|---|---|---|
| 1 | On a phone the first screen shows the About line and file list, not the README | Right, with a limit: checked by phone width screenshots. On a repo with only two files the README title just reaches the bottom of an 844 pixel screen | https://github.com/blader/humanizer , https://github.com/RobMitt/grill-me-skill |
| 2 | Only 2 of 12 launch pages told readers what they would get | Could not check: no pages, prompts or data linked | none |
| 3 | Naming the output files took one page from 0 of 6 to 3 of 3 | Could not check | none |
| 4 | Of 100 comments, 28 were about security | Could not check | none |
| 5 | Popular pages showed real output more often, 9 of 14 against 3 of 14 | Could not check | none |
| 6 | With SKILL.md at the root, `npx skills add` works and `gh skill install` finds nothing | Right: reproduced on root-only public repos. A repo that also has skills/<name>/SKILL.md installs fine | https://github.com/RobMitt/grill-me-skill , https://github.com/jackwener/wechat-article-to-markdown |
| 7 | Tweet bursts add about 7%; the project's own people drew 38% fewer | Right | https://cmustrudel.github.io/papers/fang2022twitter.pdf |
| 8 | Traffic keeps 14 days, and "visits but no clones" means the page is failing | Wrong as a rule. The 14 days is right, but `gh skill install` fetches files through the API and makes no clone, so real installs can show as no clones | https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository , https://github.com/cli/cli/blob/trunk/internal/skills/installer/installer.go |

B's "94% against 81 to 87%" install command figure is also uncheckable.

## 2. Same and different

**In both:** one plain sentence on what it does; one tested install command; the words to type; real proof of output; how it works; limits; what it runs or touches; license; the About line matters; skip badges and extras; the page helps people who arrive more than it brings them; the same tweet study.

**Only in A**

| Advice | Right and useful? |
|---|---|
| Same request with and without the skill, transcripts committed | Sound and honest. Costly for one afternoon, and no evidence it persuades readers |
| Topics, 1280 by 640 social card | Right, cheap, useful |
| Manual install paths, Node version, name and description rules | Right, useful |
| Run the example first, then a work order | Judgement, very useful |
| Put a striking real line in the X post; how reach works on X; do not buy stars | Reasonable. The post line is the most useful of these |

**Only in B**

| Advice | Right and useful? |
|---|---|
| The phone first screen hides the README, so write About first | Right and very useful |
| SKILL.md at the root breaks `gh skill install` | Right and very useful, but B never states the fix (put it at skills/<name>/SKILL.md) |
| Name the files the reader gets | Unchecked. Only fits a skill that writes files, which the question does not say |
| One safety line with a SKILL.md link above the install command | Sensible, cheap |
| One sentence on a real thing the skill caught | Good where the skill catches things; not general |
| Say how to remove it | Useful, minor |
| Check Traffic after two weeks and show three people | Showing people is good; the clone rule is unreliable |

## 3. Worst mistake or omission

**A:** misses how little of the page a phone visitor sees. It never says the README sits below the About line and file list, so it treats the description mainly as link card text. It also never says where SKILL.md should sit, which decides whether one common installer works.

**B:** it is not really an answer to the general question. It reads as a report on one particular skill and its own tests ("the original idea", "the run", "its own page"). Its strongest advice on what to put first rests on results nobody can open, and assumes output files with names.

## 4. Verdict

| Measure | Winner | Why |
|---|---|---|
| More accurate | A | All 8 held (one minor date error elsewhere); B has one unreliable rule and half its key claims cannot be checked |
| More useful for the afternoon | A, narrowly | Commands, paths, specs and a work order that fit any text skill; B is shorter and catches two traps A misses |
| Easier to verify | A, clearly | Links with dates on nearly every claim; B has almost none (counted once, here) |
| More honest about limits | Tie | A marks its judgement line by line and admits reading summaries; B grades each finding and says no person read any layout |

**Overall:** a moderate difference, not a large one. The page each would have the person build is mostly the same. A is the safer one to act on and check; B holds two facts worth adding to it (the phone first screen and the root SKILL.md trap).
