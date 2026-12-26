# Synthesis: what should a new skill's GitHub page contain at launch? (2026-12-26)

Ten research agents: four topic agents, an audit, two follow-ups, two red teams and a second audit. The topic files hold the details. Where an audit corrected a file, this page uses the corrected version. The second audit also checked this page, and its corrections are in.

## The one-line answer

Say in one sentence what the skill does, name the files the reader will get, show one tested install command and the exact words to type, and link one real thing the skill caught. Expect the page to help people who arrive, and not to bring people in.

## What the evidence says, ranked

1. **On a phone, GitHub shows almost none of the README at first.** It shows the About line and the file list. Strong for a 390 by 844 browser window, not tested on a real phone: seen on live pages such as [this one](https://github.com/heydamir/unslop) (file 2; the audits reloaded some of them).
2. **Strangers understand what a skill does, but not what they will get.** All 12 launch pages tested got "what does it do" right. Only 2 of 12 got "what would I have in hand" fully right, and 5 of 12 "what do I type". Moderate: the readers were AI models, not people (file 4).
3. **Naming the output files fixes that.** On [one page](https://github.com/cloudflare/security-audit-skill) it went from 0 of 6 readers to 3 of 3, and in a second test names got 4 of 4, an excerpt 1 of 4 and a run table 0 of 4. Moderate, same limit (files 4 and 7).
4. **People worry about safety first.** Of 100 comments, 28 were about security ([example](https://news.ycombinator.com/item?id=50992969)), 17 about READMEs that read as AI written ([example](https://news.ycombinator.com/item?id=47090757)), and 16 said to read the files before installing. Moderate: the comments were searched for, not sampled (file 3).
5. **Popular skill pages more often showed real output at launch,** 9 of 14 against 3 of 14 ignored ones. Weak: a small sample coded by hand, and the popular authors had a median of 1,953 followers against about 10 (file 1).
6. **An install command doesn't set a page apart.** 94% of popular pages had one, and so did 81 to 87% of ignored ones (file 1).
7. **Some install commands fail.** With `SKILL.md` at the root, [`npx skills add`](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md) works and [`gh skill install`](https://cli.github.com/manual/gh_skill_install) says "no skills found". Putting it at `skills/<name>/SKILL.md` avoids this. Strong: tested (file 6).
8. **No study shows that a README causes stars.** The best causal study ([Fang and others, 2022](https://cmustrudel.github.io/papers/fang2022twitter.pdf)) found that a burst of tweets adds about 7% to a repository's new stars, and that bursts from the project's own people drew 38% fewer than bursts from others. Strong for the tweets, none for the page (file 2).

## Where the original idea has to bend

The original ideas are the obvious ones for a page like this.

| Original idea | Problem found | Fix |
|---|---|---|
| Lead with a sample of the output | Only 1 of 4 readers of an excerpt could fully say what they would get, and all 4 called it templated | List the file names, add one proof sentence with a link, and put the table lower down |
| Put install at the very top | It asks for trust before giving a reason to trust | One line on what the skill runs and touches, with a link to `SKILL.md`, above the command |
| The README is the first impression | On a phone it isn't on the first screen | Write the About line first, and give the link card the same message |
| Copy the most popular pages | Their authors had large audiences, and [stars can be bought](https://arxiv.org/pdf/2412.13459) | Copy only what a reader test or a direct check supports |

## Recommendation

A merge of the two finalists. It follows the install-first red team's order and adds the proof sentence. The proof-first red team said to test first, with names and proof above install. That test was not run.

On the first screen, in this order:

1. The name, then one sentence: what you ask it and what you get back. Use the same sentence as the About line.
2. One line on what it runs and touches, ending in a link to `SKILL.md`.
3. One tested install command.
4. The exact words to say.
5. The files you get, by name. If the skill writes none, a short before and after of one real request (not tested).
6. One sentence on a real result, such as something it caught, linked to the place.

Below that: a short table of the run, how it works, cost, limits and when not to use it, installing by hand, removing it, license. Add a `LICENSE` file before posting: without one, others may not copy, distribute or adapt the skill.

Leave out at launch: badges, a star chart, translations, a table of contents, and any number nobody can check.

## Kill criteria

GitHub's [Traffic tab](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository) keeps 14 days, so look at it within two weeks of the post. Hardly any visits means the page was never the problem. Plenty of visits and hardly any clones is a hint, not proof, that the page isn't answering something, because some ways of installing don't clone. In that case show the page to three people and fix the first thing they miss.

## Biggest threats

1. The run shows that checking catches mistakes. It doesn't show that rounds beat asking once, and on this question they mostly didn't. See the comparison below.
2. No person has read any of these layouts. Every reader was an AI model.
3. The example is about its own page, picked by the skill's author.

## Was it worth ten agents?

The red team's best attack was that nothing here compares the rounds with simply asking. So one agent on the same model got the same question, once, with no rounds. It used 176,352 tokens against 1,735,292.

A judge that didn't know which was which checked the main claims in both answers. It found "a moderate difference, not a large one" and said both would lead to mostly the same page. It preferred the one agent's answer: more accurate on the claims it could check, easier to verify, narrowly more useful. The two tied on honesty about limits. The judge read this synthesis without its pointers to the topic files, which cost it on ease of checking, and an earlier version of the kill criteria was wrong. Both are fixed here, and the comparison was not run again.

What only the rounds found: how little of the page a phone visitor sees, the install command that fails, which format tells a reader what they will get, and a list of the run's own mistakes.

One question, one run of each, judged by a model from the same family. The [answer](one-agent/answer.md) and the [verdict](one-agent/verdict.md) are here in full.

## Not verified

- Any effect of the page on stars or installs.
- The merged first screen, as a whole, with any reader.
- How X shows the link card today. No current X document was found.
- Whether the order of the parts matters once all of them are there.

## Research index

| File | Topic |
|---|---|
| [plan.md](plan.md) | The question, the constraints and the waves |
| [1-popular-vs-ignored.md](1-popular-vs-ignored.md) | Popular skill pages against ignored ones from the same months |
| [2-published-evidence.md](2-published-evidence.md) | Studies and platform documents |
| [3-what-people-say.md](3-what-people-say.md) | 100 comments from people who install skills |
| [4-live-test.md](4-live-test.md) | What a stranger gets from the first screen |
| [5-audit.md](5-audit.md) | What was wrong in files 1 to 4, and what was missing |
| [6-install-path.md](6-install-path.md) | Every install route, tested |
| [7-showing-output.md](7-showing-output.md) | How to show a skill with no pictures |
| [8-red-team-proof-first.md](8-red-team-proof-first.md) | The case against leading with proof |
| [9-red-team-install-first.md](9-red-team-install-first.md) | The case against leading with install |
| [10-second-audit.md](10-second-audit.md) | What was wrong in files 6 to 9 and in this page |
| [one-agent/](one-agent/) | The same question asked once, and the blind comparison |
| [cost.md](cost.md) | Tokens and time for each agent |
