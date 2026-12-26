# How a skill with no pictures shows what it does

All READMEs and linked files read on 2026-12-26. The test readers are AI models (Claude Haiku) standing in for people.

## Headline

- Popular launch pages showed a sample of real content far more often: 9 of 17 against 7 of 58. Names of output files only: 4 of 17 against 3 of 58.
- No single format has enough cases to rank from launch pages, and the two groups differ hugely in audience.
- In the reader test, file names did best on "what would you have": 4 of 4 right, against 1 of 4 for an excerpt and 0 of 4 for a run table.
- All 4 excerpt readers called it templated or machine made (1 of 4 for names, 1 of 4 for the table). All 12 said "maybe" to installing.
- Advice: name the files first. Add a short table of one real run, failures included, only if you have one. That combination was not tested.

## Round 1: which pages, and what they show

**Selection rule.** From the saved launch READMEs (32 popular, 124 with under 25 stars), keep those where:

1. the prose is English;
2. the repo is a skill or skill set, not an app, library, list or research project;
3. its main output is text, code or a process, not an image, video, audio, web page or interface design, slides, diagram, map or 3D or CAD model;
4. popular only: the launch README is within 10 days of repo creation.

**Count: 17 popular, 58 ignored.** Rules 2 and 3 were applied by hand by one AI coder who knew the group.

**Kinds.** A record can show more than one. "Sample" means any of the first four: before and after, transcript, excerpt of a produced file, table of a run. A list of the skill's own files, example prompts and feature tables count as nothing.

| What the launch page shows | Popular (17) | Ignored (58) |
|---|---|---|
| Any sample of real content | 9 (53%) | 7 (12%) |
| Before and after | 4 (24%) | 1 (2%), copied from a popular skill |
| Transcript or exchange | 1 | 3 |
| Excerpt of a produced file or output | 2 | 3 |
| Table of a run | 2 | 0 |
| Only names of output files | 4 (24%) | 3 (5%) |
| Only a picture or GIF of output | 1 | 2 |
| Nothing | 3 (18%) | 46 (79%) |

**Too small:** every row except "any sample" and "nothing" is 4 cases or fewer on each side.

**Popular, samples.** "Above" is rendered words before the sample. Length is non blank lines.

| Page | Shows | Lines | Above | Names the input or command | Links the full output |
|---|---|---|---|---|---|
| [ponytail](https://github.com/DietrichGebert/ponytail/blob/731d3193e74dbce3a63343cdfa73d22a55be2e10/README.md) | before and after | 5 | 158 | yes | yes |
| [caveman](https://github.com/JuliusBrussee/caveman/blob/6a6c144f28c3329024df2a0279b9c89f27c2d191/README.md) | before and after | 19 | 82 | no | no |
| [humanizer](https://github.com/blader/humanizer/blob/c78047bd4300e5a995d37ae8c7684aa2d53326cd/README.md) | before and after | 27 | 478 | yes (the before text) | no |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd/blob/6b92a902b695f4fb778062a2073bf2ca2a6c34c5/README.md) | before and after | 17 | 198 | no | no |
| [last30days](https://github.com/mvanhorn/last30days-skill/blob/3a4a727f4bd50cac012bbaab9b5d4df0ea791ebc/README.md) | transcript | 40 | 284 | yes | no |
| [prompt-master](https://github.com/nidhinjs/prompt-master/blob/c00083580b824806e95b1de01d388dc4faa34702/README.md) | excerpt | 10 | 422 | yes | no |
| [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill/blob/f408778c25c5f898f3d0fd98dea1f5cd49a1f202/README.md) | excerpt | 13 | 569 | yes | no |
| [graphify](https://github.com/Graphify-Labs/graphify/blob/4210de270f4345d796b90dd33c2b3e9f95e6f157/README.md) | table of runs | 5 | 2,339 | yes | yes |
| [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/879d224bb712c3770f8a152f5276d9d3426d74f1/README.md) | table of a run | 9 | 1,503 | no | no |

**Popular, the rest.** File names: [security-audit](https://github.com/cloudflare/security-audit-skill/blob/4de1ac80123057dd73c586cd3862a6c85a2b8a5e/README.md) (2 lines, 146 above), [book-to-skill](https://github.com/virgiliojr94/book-to-skill/blob/88272736fd5fbde6c15d76cd47fb9d081804403a/README.md) (8, 152), [planning-with-files](https://github.com/OthmanAdi/planning-with-files/blob/dcb92c0a64215bbfd55d8314fa04d69cccbcd05e/README.md) (3, 320), [rea-video](https://github.com/JuneYaooo/rea-video/blob/ece7279627c13c77f13e1fa49148faaa3a2967b1/README.md) (4, 487, also a GIF and links to reports). Picture only: [claude-seo](https://github.com/AgriciDaniel/claude-seo/blob/4ebdbaab4dcf0c409c04b53e40b9658a1da2d461/README.md) (GIF, 30 words above). Nothing: [superpowers](https://github.com/obra/superpowers/blob/accb1231fc4759248d692a450d9c340593d112f8/README.md), [karpathy guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/3cf049fa3e1d7baf76a7239cc990f00a0c3bf60e/README.md), [academic-research-skills](https://github.com/Imbad0202/academic-research-skills/blob/a55c972f435ba004c311291ca9421057458caaca/README.md).

**Ignored, the ones that show something** (not named).

| # | Shows | Lines | Above | Note |
|---|---|---|---|---|
| 1 | before and after | 27 | 683 | copied from a popular skill |
| 2 | transcript | 17 | 154 | uses a made up name, reads as an illustration |
| 3 | transcript | 14 | 521 | steps in brackets, not real output |
| 4 | transcript | 16 | 426 | command, then one line of result |
| 5 | excerpt | 30 | 467 | input file, parsed output, result |
| 6 | excerpt | 4 | 182 | summary counts and a report file name |
| 7 | excerpt | 2 | 624 | two log lines |
| 8 | file names | 9 | 659 | folder tree |
| 9 | file names | 5 | 438 | output folder names |
| 10 | file names | 5 | 384 | two output files |

Two more ignored pages show only screenshots (260 and 284 words above).

Median of samples: popular 13 lines and 422 words above (n = 9), ignored 16 lines and 467 words above (n = 7). No useful difference in either.

## Round 2: does it look real?

- Samples that link a full output file: popular 2 of 9, ignored 0 of 7.
- Samples that say they came from a real run: popular 1 of 9 by wording (ARIS, "A real overnight 4-round run"), ignored 0 of 7. graphify shows it instead, by linking the output folders.
- Most samples give no way to tell an actual run from a written illustration. I did not check whether any is genuine.

## Round 3: reader test

**Page used:** [graphify](https://github.com/Graphify-Labs/graphify), because it publishes a [real input, report and evaluation](https://github.com/Graphify-Labs/graphify/tree/934957cbfded71dbb23d34cef6b8f6c9c79ead9a/worked/mixed-corpus). The repo's name stayed on the page, so a reader could have known it. No answer showed that.

**Same in all three:** one description line, the install commands, `/graphify .`.

**Different:** (A) the README's three file names with one line each; (B) 9 lines cut from `GRAPH_REPORT.md`, with a date and link; (C) a six row table built from `review.md`, with a date and link, including two steps that came out empty.

4 fresh readers each. Full text and answers: `data/readers/batch3-output-formats.md`.

**Scoring rule, same for every answer.** "Have" is right if it names at least one output file, partly if it describes a graph or report only in words, can't tell if it gives nothing. "Templated" counts if the answer calls any part templated or machine made.

| | A: file names | B: excerpt | C: run table |
|---|---|---|---|
| What it does, right | 4 | 4 | 4 |
| Words to type, right | 4 | 4 | 4 |
| In hand: right / partly / can't tell | 4 / 0 / 0 | 1 / 3 / 0 | 0 / 3 / 1 |
| Called templated or machine made | 1 | 4 | 1 |
| Called the sample honest or a sign of a real test | none | none | 3 |
| Install: yes / maybe / no | 0 / 4 / 0 | 0 / 4 / 0 | 0 / 4 / 0 |
| Doubted the odd package name | 4 | 4 | 4 |

What the answers add:

- **A** left readers asking for a sample. One wrote "I'd want to see a real `GRAPH_REPORT.md`".
- **B** looked like "a raw tool dump" to one reader and "template-generated" to another. A linked file the reader did not open proved little: "Can't tell if the report is real, because the linked file isn't shown."
- **C** earned credit for showing empty results, and drew the eye to them: "it failed to produce two of the six outputs". The table never said where the output is saved, so readers could not say what they would get.
- **All three:** 12 of 12 questioned the doubled letter in the package name `graphifyy`. An unusual name needs a few words beside it.

## Round 4: looking for evidence against

- **The "in hand" win is close to built in.** Only A listed the files. The finding is that an excerpt or a table does not replace that list, not that a list persuades.
- **Verdicts did not move.** 12 of 12 "maybe". This test found no format that makes anyone more likely to install.
- **One excerpt, one table.** B was raw tool output full of the tool's own headings. A plain written report might not read as templated.
- **B and C come from different runs** of the same test folder (dated 2026-04-05 and 2026-04-04) and disagree: the report lists surprising connections, the evaluation says there were none. Readers saw only one of the two.
- **C's evaluation was written by an AI model**, as its own header says. The readers were not told.
- **The page gap may be effort or audience**, not the sample. Popular owners had far more followers (see file 1).
- **Recheck:** searched the pages coded "nothing" again for missed samples. Found only example prompts. No code changed, so I stopped at four rounds.

## Pattern 1: the files you get

Use this when the skill writes files. Fits about one phone screen (not tested on a phone).

~~~markdown
# {name}

{One sentence: what you type or ask, and what it does with it.}

```
{install command}
```

Then tell your agent: `{words that start it}`

## What you get

- `{file 1}`: {what is in it, in your words}
- `{file 2}`: {what is in it}
- `{file 3}`: {what is in it}

{One line: what it sends out, what it costs, what it changes. Only what you have checked.}

[A real `{file 1}` from a run on {what}, {date}, unedited]({link})
~~~

Basis: 4 of 4 readers right on "what would you have"; an earlier order test gave 3 of 3 against 0 of 6. Weak side: readers still asked to see a sample, hence the link.

If the skill writes no files, replace the list with a before and after of one real request, about 10 lines. That format was not tested here; it rests on the launch pages (4 of 17 popular).

## Pattern 2: one real run

Use this only if you have a run you can publish unedited.

~~~markdown
# {name}

{One sentence on what it does.}

```
{install command}
```

Then tell your agent: `{words that start it}`

## One real run

I asked: "{the exact request}" ({date}, {agent and model})

| Step | What came out |
|---|---|
| {step} | {count or result} |
| {step} | {count or result} |
| {check step} | {kept N, threw out N: main reason} |
| {last step} | `{output file}`: {what is in it} |

Not good at: {one thing this run showed}.

[Everything it produced, unedited]({link to the folder})
~~~

Basis: 3 of 4 readers took the empty results as a sign of a real test. Weak side: 0 of 4 could say what they would have, so the last row must name the file. That fix was **not tested**. Two columns are to keep it readable on a phone, also not tested.

## Not verified

- No human readers. 4 AI readers per version is very few, and they read every word.
- Whether a format changes stars or installs.
- Coding of pages: one AI coder, not blind. Long READMEs were searched by heading and pattern, then read in part, so a sample under an unusual heading may be missed.
- Whether any sample on any page is genuine.
- How the pages looked rendered, and on a phone.
- Both patterns as written. Neither was shown to a reader in that exact form.
- Pattern 2 assumes a run with a check step that rejects things. The test page had no such step.
