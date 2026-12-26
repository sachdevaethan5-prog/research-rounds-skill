# Second audit: files 6 to 9, the synthesis and the costs (2026-12-26)

## Bottom line

- The recommendation stands. The counts, reader scores and token total are right.
- The synthesis needs fixes: one unsourced detail, one misquote, one link that does not support its claim, some wording that is too strong, and two things lost on the way (the license file, and what to do when a skill writes no files).
- Nothing left to research would change the decision. The waves stop here.

## 1. Contradictions

| # | Conflict | Settled |
|---|---|---|
| 1 | **Order.** `7-showing-output.md` lines 260 to 268: install, words, file names. `8-red-team-proof-first.md` lines 71 to 75: names, proof, install, words. `9-red-team-install-first.md` lines 83 to 88: safety line, install, words, names. | Not settleable. Order was never tested with the same parts (file 9, line 25). `synthesis.md` lines 33 to 38 take file 9's order and add file 8's proof sentence. That is a judgment. |
| 2 | **Verdict.** File 8 line 84: "test first", with a test plan (lines 86 to 98). File 9 line 98: "go". `synthesis.md` line 31: "Both red teams ended close to it". | Too strong. The test was never run, and file 8 wanted names and proof above install. |
| 3 | **Safety line.** File 9 line 85 puts it above install. File 8 line 78 puts "what it touches" below the first screen (line 76 keeps needs and cost just after install). | Judgment. It is one line, so follow file 9. |
| 4 | **Fix for readers of an excerpt.** `synthesis.md` line 24 says "File names first", but lines 35 to 37 put file names fifth, after install. | Internal slip. See correction 4. |
| 5 | **License.** `6-install-path.md` line 118 and file 8 line 80 say add a license file before listing. `synthesis.md` line 40 only lists "license" among things below the first screen. | [GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), checked by the first audit: without one, others may not copy, distribute or adapt the work. Say "add a LICENSE file". |

The 9 of 17 against 7 of 58 in file 7 and the 9 of 14 against 3 of 14 in file 1 are different samples and definitions, not a conflict.

## 2. The synthesis against its sources

| Line | Claim | Result |
|---|---|---|
| 11 | Phone first screen shows About and files, not README | **Held** in a 390 by 844 browser window, not a real phone (file 2, line 150). I reloaded [unslop](https://github.com/heydamir/unslop), [humanizer](https://github.com/blader/humanizer) and [norma-design-code](https://github.com/lvsiba-pixel/norma-design-code): no README text above the fold on any. |
| 11 | "with four it doesn't" | **No source.** No research file tested four files. The two file case rests on `one-agent/verdict.md` line 132. The unslop link does not show either case. |
| 11 | "rerun by the audit" | The first audit reran norma-design-code only, not the linked page. |
| 13 | 0 of 6 to 3 of 3; names 4 of 4, excerpt 1, table 0 | Held (file 4, lines 75 to 77; file 7, line 228). |
| 14 | 28, 17, 16 comments | Match the theme table in file 3. Two examples reopened: both real. |
| 15 | 9 of 14 against 3 of 14; 1,953 against about 10 | Held. The follower medians are for all 32 and 62 repos, not the 14 hand coded. |
| 16 | 94% against 81 to 87% | Held. |
| 17 | Root `SKILL.md`: one command works, one fails | Held by test (file 6) and reproduced in the verdict. **The link is wrong:** commands.md does not say a root file is found in a repo. [creating-skills.md](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md) does. The fix (`skills/<name>/SKILL.md`, file 6 line 119) is missing. |
| 18 | 7%, and 38% fewer | Held in the [PDF](https://cmustrudel.github.io/papers/fang2022twitter.pdf): stars within 3 days of a burst. The repos studied were already gaining stars (median 9 before). |
| 22 to 27 | "couldn't say what they would get" | **Too strong.** 1 right, 3 partly (file 7, line 228). "All 4 called it templated" held. |
| 37, 39 | Name the files; one thing it caught | **Too narrow for a general answer.** Not every skill writes files or catches things. File 7 line 279 gives the fallback: a before and after, not tested. |
| 42 | Leave out sponsors | No research file covers sponsors. The rest has weak support (file 2 line 135, file 3 line 86). |
| 46 | Traffic keeps 14 days | Held. GitHub's page says full clones count and fetches do not. |
| 58 | "moderate, not large" | **Misquote.** Verdict line 184: "a moderate difference, not a large one". |
| 56 to 60 | Tokens, judge's preference, what only the rounds found | Held. |

## 3. Recompute

**Reader scores (file 7, lines 224 to 232)**, from `data/readers/batch3-output-formats.md`, with file 7's rule:

| | A: names | B: excerpt | C: table |
|---|---|---|---|
| What it does, right | 4 | 4 | 4 |
| Words to type, right | 4 | 4 | 4 |
| In hand: right / partly / can't tell | 4 / 0 / 0 | 1 / 3 / 0 (B2 names the report file) | 0 / 3 / 1 (C3) |
| Called templated or machine made | 1 (A1) | 4 | 1 (C4) |
| Sample seen as honest | 0 | 0 | 3 (C1, C2, C4) |
| Install: maybe | 4 | 4 | 4 |
| Doubted the package name | 4 | 4 | 4 |

All match.

**Cost.** The nine rows add to 1,591,095. Time 1,197 + 306 + 219 + 85 = 1,807 seconds, about 30 minutes. 33 readers matches 12 + 9 + 12. The one agent's 176,352 is about a ninth. The blind judge and this second audit are not in either figure.

## 4. Did the first audit's corrections reach the synthesis?

- **Yes:** it repeats none of the three wrong or unsupported claims (507, topic tags, 0 stars). It states the limits on the reader test and the hand coding.
- **No:** the license advice (conflict 5).
- **Still wrong in the topic files**, which are published beside the synthesis: file 1 line 97 (507, should be 502), file 2 line 31 (the 0.49 is how popular a repo's topics are, not whether it has tags) and so lesson 7, and file 3 line 67 ("0 stars is not fatal" does not follow). Fix them or mark them.

## 5. Is there a gap left?

No. Nothing left would change the decision, so the waves stop here.

What is open: order of parts, the merged first screen with a reader, how X shows the card, and any effect on stars. More AI agents cannot settle the last two, and file 8's AI reader test could move one table or sentence but not the parts. The useful check is the one already named: show the finished page to three people.
