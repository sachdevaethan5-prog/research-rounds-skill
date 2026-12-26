# What a new Agent Skill's GitHub page should contain on launch day

Researched 2026-12-26. "Accessed" means the page shows no publication date I could use, so the date is when I read it. Lines marked **Judgement** are my inference, not something a source measured.

## Short answer

Put up one plain sentence saying what the skill does, one real unedited example of its output as text, one install command, how to call it, how it works, what it does badly, what it touches on the user's machine, and a license. Leave the rest for later. The page mostly affects whether an arriving visitor stays and tries it. How many arrive depends far more on who posts, who else repeats it, and luck.

## 1. What goes on the page, in order

**Above the README**

- **Repository name, one-line description, a few topics.** Without a custom social image, a shared repository link shows basic repository information and the owner's avatar ([GitHub Docs, social preview](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview), accessed 2026-12-26), so the description is part of your post. Topics help people find repositories by subject ([GitHub Docs, topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics), accessed 2026-12-26).

**The README, top to bottom**

1. **Name and one sentence:** what it does and when you would use it.
2. **A short real example:** the request, then an excerpt of what came back (section 3).
3. **Install and first use:** one command, a manual fallback, and one prompt to paste. `npx skills add owner/repo` installs from a Git repository into Claude Code, Codex, Cursor and others, and needs Node.js 22.20 or later ([vercel-labs/skills](https://github.com/vercel-labs/skills), accessed 2026-12-26). Manual folders are `~/.claude/skills/<name>/` for Claude Code, called with `/<name>` ([Claude Code docs](https://code.claude.com/docs/en/skills.md), accessed 2026-12-26), and `$HOME/.agents/skills` for Codex, called with `$<name>` ([Codex docs](https://learn.chatgpt.com/docs/build-skills.md), accessed 2026-12-26). Run your own command on a clean setup before posting.
4. **How it works:** a short numbered list of the steps the skill makes the agent take. For a process skill, this is the product.
5. **Limits:** when not to use it, what it is weak at, what you have and have not tested. State time or token cost only if you measured it.
6. **What it touches:** scripts it runs, files it writes, network calls. Snyk scanned 3,984 public skills and found a critical issue in 13.4% and 76 confirmed malicious payloads ([Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/), 2026-02-05). **Judgement:** a careful visitor will want to know this before installing a stranger's skill.
7. **License**, with a LICENSE file. With no license, default copyright applies and others may not reproduce, distribute or adapt the work ([GitHub Docs, licensing](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), accessed 2026-12-26).

Also check the skill itself: `name` must match its folder, `description` must say what it does and when to use it (limit 1024 characters), and keeping SKILL.md under 500 lines is recommended ([Agent Skills specification](https://agentskills.io/specification), accessed 2026-12-26).

**What the research on READMEs supports, and what it does not**

- A study of 5,000 repositories found that popular ones had more lists, more links and more README updates, after controlling for things like topic and license. Their READMEs averaged 12,396 characters against 3,116. The authors say plainly that they cannot show cause ([Wang, Wang and Chen](https://petertsehsun.github.io/papers/jss_2023_readme.pdf), preprint dated 2023-08-15).
- GitHub's own list of what a README usually covers: what the project does, why it is useful, how to get started, where to get help, who maintains it ([GitHub Docs, READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes), accessed 2026-12-26).
- **Judgement:** do not pad to reach a length. Longer READMEs probably come with bigger, older projects as much as they cause anything.

**Wait**

| Later | Add it when |
|---|---|
| Logo, banner art, badges | Probably never needed for this skill |
| Demo video or GIF | Someone cannot picture it from the text |
| Plugin or marketplace packaging | Users ask. Both vendors point to plugins for wider distribution ([Claude Code](https://code.claude.com/docs/en/skills.md), [Codex](https://learn.chatgpt.com/docs/build-skills.md), accessed 2026-12-26) |
| Releases, changelog | The first real change |
| Contributing guide, issue templates, code of conduct | Someone else shows up |
| Docs site, translations, comparison with other skills, testimonials | You have users and real material |

A custom social image is optional. It is the one "later" item I would do today if time is left: a plain card with the name and the one sentence, 1280 by 640, under 1 MB ([GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview), accessed 2026-12-26).

**One afternoon, in order (Judgement):** run the example first, since it may show the skill needs fixing. Then write the README, test the install on a clean setup, add the license, set description and topics.

**After launch:** keep the README current. Update frequency was one of the features that best separated popular repositories ([Wang et al.](https://petertsehsun.github.io/papers/jss_2023_readme.pdf), 2023-08-15, correlation only).

## 2. How much the page can change, compared with who posts

**No study I found gives a percentage split, and none tests Agent Skill pages.** What exists points one way.

**Who posts, and chance**

- Across 1.6 million Twitter users, the largest spreads of a link tended to start with people who had many followers and had spread things before. Links that raters found more interesting spread somewhat more, but rating the content did not help predict which ones would, and most links did not spread at all ([Bakshy, Hofman, Mason and Watts](https://www.microsoft.com/en-us/research/?p=162831), 2011).
- Even the best models with rich information explained under half of the variation in spread ([Martin et al.](https://www.microsoft.com/en-us/research/?p=215389), 2016).
- In an experiment with 14,341 people choosing songs, showing what others had downloaded made success both more unequal and less predictable ([Salganik, Dodds and Watts, Science](https://www.cs.toronto.edu/~bor/303s19/docs/salganik_dodds_watts.pdf), 2006).
- Randomly given early support (money, ratings, awards, signatures) raised later support on four sites ([van de Rijt et al., PNAS](https://pmc.ncbi.nlm.nih.gov/articles/PMC4024896), 2014).

**Tweets and stars**

- A study of 44,544 tweets about 2,370 repositories estimated that a burst of tweets raised new stars by about 7% over three days. The treated repositories had a median of 9 stars in the comparison window before, so this is a small absolute gain, and these were not brand new projects.
- More original tweets meant a bigger effect. Bursts written by the project's own contributors drew 38% fewer new stars than others.
- Source for both: [Fang, Lamba, Herbsleb and Vasilescu, ICSE](https://cmustrudel.github.io/papers/fang2022twitter.pdf), 2022-05. **Judgement:** one other person who actually uses it and says so is worth more than polish on your own page.

**The link post itself**

- Buffer's data on 18.8 million posts: since March 2025, link posts from accounts without Premium had a median engagement rate of zero; Premium accounts averaged about 0.28% on link posts ([Buffer](https://buffer.com/resources/links-on-x/), 2025-10-14).
- X's then head of product denied that links are penalized and advised putting the link in the post with enough context ([report](https://roboin.io/article/en/2026/04/13/x-denies-link-deboost-recommends-in-post-links/), 2026-04-13). The two statements are not the same measurement, and I cannot settle it.
- X's published ranking code draws on posts from followed and unfollowed accounts, discounts the unfollowed ones, and scores predicted actions such as replies, reposts, dwell and link clicks ([xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), last update 2026-10-26).
- **Judgement:** make the post worth reading without the click, for example by putting the example's most striking real line in it.

**Stars**

- Three in four of 791 surveyed developers consider star count before using or contributing to a project; many of those also weigh code and documentation quality, activity, license and owner ([Borges and Valente](https://arxiv.org/pdf/1811.07643), 2018). Zero stars is a handicap the page cannot remove.
- Do not buy stars. A study found that fake stars helped for under two months and then became a liability ([He et al., ICSE 2026](https://arxiv.org/pdf/2412.13459), version of 2025-09-06).

**Verdict (Judgement):** with 0 stars and a small following, expect few visitors whatever you write. The page can turn a confused visitor into one who tries the skill, and it gives anyone who does like it something easy to pass on. That justifies an afternoon, not a week. A quiet launch is weak evidence that the skill or page is bad.

## 3. Showing a skill that produces text and process

Show **one real run**, with the same request answered without the skill beside it.

Anthropic's authoring guide already tells you to do the comparison: run representative tasks without the skill, record the failures, and measure against that baseline ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), accessed 2026-12-26).

How to do it honestly:

1. Pick a task you actually have, not one built to flatter the skill. Choose it before seeing any output.
2. Run it twice in fresh sessions, same model and same prompt, with and without the skill.
3. In the README, show the prompt and the few lines where the two differ, quoted exactly. Mark every cut.
4. Commit both full transcripts and link them. Strip private details and say that you did.
5. State the model, the date, and that this is one run of each. If you ran more, say how many and how you chose.
6. If the skill loses somewhere (slower, longer, misses something the plain run caught), say so.

For process, add the numbered steps and, if the run shows it, a short real trace of the step that changes the outcome.

Two existing patterns to borrow:

- [blader/humanizer](https://github.com/blader/humanizer) (84,525 stars, accessed 2026-12-26; repository created 2026-01-18) is a text-only skill. It opens with an install command, then shows before and after tables and a full worked example, and has an "Evidence and limits" section.
- [obra/superpowers](https://github.com/obra/superpowers) (343,841 stars, accessed 2026-12-26) is a process skill set. It shows itself in prose: a walkthrough and a numbered workflow.

These are survivors with large audiences. Their pages show a workable format, not the reason they became popular.

## What is weak here

- No study covers Agent Skill launch pages. The README and tweet evidence is about general GitHub repositories, mostly ones that already had some attention, and much of it predates coding agents.
- Except for the song, early-support experiments and the tweet study's causal design, the evidence is correlation or vendor data.
- The recommended order of sections has no direct test behind it. It is judgement.
- I checked the van de Rijt, Bakshy and Martin findings against page summaries, not the full papers.
