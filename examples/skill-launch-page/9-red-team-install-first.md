# Red team: "install first"

The shape under attack: one sentence on what it does, the install command and the words to type, what you get, proof, then what it touches, cost and limits. Checked 2026-12-26. "File N, line M" points to the research files in this set.

## Headline

- The shape survives, with one change. A line on what the skill runs and touches, with a link to SKILL.md, must sit above the command, not at the end.
- No attack shows that putting install early loses readers or stars. No evidence shows it wins them either. Nobody tested order with the same parts (file 3, line 88; audit, section 1).
- Verdict: go, in the narrower form below.

## Attacks

### 1. It asks for trust before earning it (strongest)

For:
- Security is the largest theme, 28 of 100 comments (file 3, line 59). "There is zero reason to install untrusted text from a random git repo." ([HN, 2026-12-21](https://news.ycombinator.com/item?id=50992969), quoted in file 3).
- 11 of 12 first screens drew doubt about author, license or safety (file 4, line 58).
- The shape as given puts "what it touches" last, so the answer to the biggest worry comes after the ask.

Against:
- No evidence that order changes trust. In the order test, a rules section placed first made readers say the skill sounded careful, but did not show they would install (file 4, line 82). In the format test, all 12 readers said "maybe" (file 7, line 99).
- Proof placed high is not a proven fix: all 4 excerpt readers called the excerpt templated or machine made (file 7, line 97).

Judgment: it lands against the order inside the shape, not against install near the top. Fix by moving one line up.

### 2. A command on top invites installing without reading

For:
- 16 comments say read the files first (file 3, line 61).
- Some readers hand the link to their agent and skip the README, 2 comments (file 3, line 74). In the skills CLI, a detected agent switches to "yes" with no confirm step ([add.ts](https://github.com/vercel-labs/skills/blob/main/src/commands/add/add.ts), read 2026-12-26).

Against:
- For a person at a terminal the same source shows security assessments when it has them, then asks "Proceed with installation?" before writing files (same file and [output.ts](https://github.com/vercel-labs/skills/blob/main/src/commands/add/output.ts), read 2026-12-26). Read from source, not run. The "Review skills before use" line prints only after install.
- Moving the command lower does not make anyone read SKILL.md. A link to it beside the command at least offers the step.

Judgment: weak as an argument about order. It supports the link to SKILL.md.

### 3. Readers given description and install could not say what they would have

For:
- Version A (what it does, then install): 0 of 3 could say what they would have (file 4, line 75).

Against:
- Version A had no "what you get" at all. The version with output file names got 3 of 3 (file 4, lines 81 and 87 say this tests content more than order).
- A later page with description, install, the words to type and then file names got 4 of 4 on "what would you have" and 4 of 4 on the words to type (file 7, lines 95 to 98). All three formats there had install first, so it does not compare orders.

Judgment: fails. It kills "description and install, then stop", not this shape.

### 4. Winners had more words above install, not fewer

For:
- Median words before install: popular 174, comparison 134 and 142 (file 1, line 129).

Against, recounted from the saved rows of file 1 (my count: 178 on 31 popular pages, against 133.5 and 142):

| Install appears | Popular (31) | Comparison A (54) | Comparison B (50) |
|---|---|---|---|
| Within 50 words | 5 (16%) | 9 (17%) | 9 (18%) |
| Within 100 words | 8 (26%) | 19 (35%) | 16 (32%) |
| Position as a share of README words, median | 17% | 31% | 26% |

- In words, winners put install a little later. As a share of the page, they put it earlier, because their pages are longer.
- Very early install is about as common in both groups.
- Popular pages that show a sample put a median 422 words above it (file 7, line 72). So the popular pages do not support "proof first" either.

Judgment: the attack is right that popular pages mostly do not open with the command. Only 8 of 31 have it in the first 100 words. It is not evidence that doing so hurts.

### 5. Most phone visitors cannot run a command there

For:
- A link from X is likely often opened on a phone (share unknown, file 2, line 150), where a terminal command is of little use.

Against:
- On a 390 by 844 screen GitHub shows the About box and file list and no README text (file 2, line 95; one of the two pages was rerun in the audit). Neither order reaches the first phone screen.
- A command block is a few lines. A phone reader scrolls past it quickly.

Judgment: fails as a reason to choose another order. It does mean the About line carries the phone visit, whatever the shape.

## What survives

Desktop first screen, in this order, nothing else above it (no badges, banner or table of contents):

1. Repo name as the title.
2. One plain sentence: what you ask it and what you get back. The same sentence is the About line.
3. One line of facts, only those checked, ending in a link: "{N} text files, {runs scripts or not}, {network and cost}. Read [SKILL.md](SKILL.md) first."
4. The one tested install command.
5. "Then say: `{exact words}`".
6. "You get:" followed by the output file names, or a short behaviour list if it writes no files.

Below the first screen: one real run (only if it exists, unedited, linked), then full detail on what it touches and cost, limits, manual install and uninstall.

Fit is not certain. With 5 entries in the file list, a 1440 by 900 desktop showed the title, one paragraph, one heading and an install command (file 2, line 96). So items 5 and 6 may fall below. Drop the "Install" heading, keep root files few, and look at the rendered page once.

Phone first screen: the About box and file list only. Item 2 is all the text the page controls there apart from file names.

## Verdict

**Go**, in the narrower form. Reordering a README takes minutes and can be undone, and the research has no result that favors another order.

One cheap check if people are at hand, not a gate: show three people who have not seen it the rendered first screen for 20 seconds. Pass if at least two can say what they would get, what they would type, and whether it runs anything on their machine. If they miss one, fix that line.

## Not verified

- No human has read any version. The reader tests used a small AI model.
- Order was never tested with the same parts.
- The narrower form was not shown to any reader, and its fit on a desktop screen was not measured.
- What share of visitors from X are on a phone, and what X's in-app browser shows.
- The skills CLI behavior was read from its main branch source, not run. When the assessment block appears for a brand new repo is unknown.
- The recount uses the saved rows and their install pattern match. It was not checked page by page, and audience differences remain.
