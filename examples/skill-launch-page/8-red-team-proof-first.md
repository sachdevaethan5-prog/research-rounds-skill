# Red team: proof first

Done 2026-12-26. "File N" means file N of this research folder, with its line number.

The option: one plain sentence, then what you get by file name plus a small table of one real run showing what was thrown out, then install and the words to type, then what it touches, cost and limits.

## Headline

- Not dead, not proven. **Test first.**
- File names earn their place. The table has no evidence that it helps, and as ordered it sits between the reader and the install line.
- The strongest attack: a list of thrown out items shows that a second pass found mistakes in the first pass. It does not show the skill beats asking once.
- The version that survives keeps one checkable sentence of proof near the top and moves the table below install.

## Attacks

### 1. It proves the wrong thing

- For: readers ask "how do you know it produces better result than /create-skill ?" ([Hacker News, 2026-05-14](https://news.ycombinator.com/item?id=48132398), quoted in file 3, line 66). A table from one run has no comparison. In the reader test all 12 said "maybe" in every version (file 7, lines 99 and 112).
- For: the planned example is this run, a study of what this page should contain. The skill's author picked the question and its agents checked their own work. I infer a stranger will see a self referential demo.
- Against: the thrown out items are concrete and checkable. The audit found a study misread (file 5, line 86), an unsupported "0 stars is not fatal" (file 5, line 67) and a wrong number (file 5, line 42). The unfixed number is still visible in file 1, line 97.
- Judgment: holds. The page can say "a second pass caught this". It cannot say "better research".

### 2. The table did worst on "what would you have"

- For: 0 of 4 fully right, against 4 of 4 for file names and 1 of 4 for an excerpt (file 7, line 96).
- Against: it scored 3 partly and 1 can't tell, and the test table never named a file (file 7, line 180). The option lists names beside it. The win for names is "close to built in" (file 7, line 111).
- Against: 3 of 4 table readers saw a sign of a real test (file 7, line 98). Only 1 of 4 called it templated, against 4 of 4 for the excerpt (file 7, line 97).
- Judgment: does not kill. It kills the table on its own. Names plus table was never tested (file 7, line 11).

### 3. The proof pushes install and usage down

- For: real launch pages left usage off the first screen 7 of 12 times and install 6 of 12 (file 4, line 92). The audit names this cost for this shape (file 5, line 109).
- Against: popular pages had more words above install, median 174 against 134 and 142 (file 1, line 129). Page length confounds that, and nobody tested order (file 5, line 121).
- On a phone no README text shows on the first screen in either order (file 2, line 9; two pages in a narrow desktop browser, not a real phone).
- Judgment: open. It costs little to put the table after install, and the evidence for putting it before is nil.

### 4. A cherry picked run proves little

- For: one run, chosen by the author. No study shows an example matters (file 5, line 106).
- Against: publishing every file unedited, mistakes included, limits the picking inside the run. It does not limit the choice of which run.
- Judgment: holds against any claim of typical results. Label it "one run", give the date and question, claim nothing more.

### 5. The example goes stale

- For: a skill's behaviour changes with its instructions, the model and the web. Updates worry some readers (4 of 100, file 3, line 70).
- Against: a dated line with the skill's commit and the model stays true as a record. The skill is pinnable by commit (file 6, line 55).
- Judgment: minor. Date it. Replace it when the stages change.

### 6. A stranger cannot check a run they did not see

- For: samples rarely prove they are real. Popular 2 of 9 linked a full output (file 7, line 76). A link nobody opens proved little to one reader (file 7, line 105).
- Against: they can check single claims at the source without trusting the run. The misread study is a public PDF ([Wang 2023](https://petertsehsun.github.io/papers/jss_2023_readme.pdf), checked in file 5, not by me).
- Judgment: weak if the folder is public and one item links straight to its source. Fatal if the table is only counts. The run files hold about 15,000 words (files 1 to 7), so "read the folder" is not a check anyone will do.

### 7. Nobody who taps a link reads a table on a phone

- For: the table is below the first screen (file 5, line 111). Too long pages draw "wall of text" complaints ([caveman 887](https://github.com/JuliusBrussee/caveman/issues/887), 2026-08-20).
- Against: I found nothing in the files that measures table reading on phones. No phone test was run (file 7, line 180).
- Judgment: "nobody" is unsupported. "Do not count on it" is fair. The About line must work without it.

### 8. The page may not matter next to who posts

- For: popular owners had a median 1,953 followers against about 10 (file 1, line 87). Outside tweets have a measured effect, about 7% more new stars per burst on established repos (file 2, lines 49 to 51). Page features are associations only (file 2, line 142).
- Against: among small authors the length and picture gaps remain, on only 7 popular repos (file 1, lines 92 to 102). No study says the page does not matter (file 2, line 142).
- Judgment: true for every page shape. It caps the effort: one afternoon, no more.

## What survives

A narrower proof first. First screen, in this order, placeholders where the run has to fill them:

1. About line and first README line: one plain sentence on what it does.
2. **What you get**, three names at most, from the linked run, marked as that run's names: `{topic file}`, `{audit file}`, `{synthesis file}`.
3. One proof sentence with a link to the exact line: "In one run on {question}, the audit caught {one real mistake}. [See it]({link})".
4. The install command.
5. `{the words that started the run}`.
6. One line on needs and cost: an agent that can start subagents and search the web, many agents per run, and the measured time or tokens if recorded. If not recorded, say so.

Below the first screen: the table (four rows at most, two columns), the full folder, what it touches, limits, uninstall, license.

Two conditions before anything is listed: the synthesis file must exist (the run is not finished until it does), and the repo needs its license (file 6, line 11).

## Verdict: test first

Do not ship the table above install on this evidence. Do not kill proof first either.

**Test.** Two drafts with identical parts. A: table above install. B: the narrow version, table below. 4 fresh readers per draft, told to answer "can't tell". If 3 to 5 people can be found (file 5, line 146), show them B on a phone as well, from the repo link.

Ask: what would you get, what would you type, what did the run catch, what do you doubt, would you install.

**Pass bar for B:**

- At least 3 of 4 name one output file.
- 4 of 4 give the words to type.
- At least 3 of 4 say what the run caught, in their own words.
- No more than 1 of 4 calls any part templated or machine made.
- With people: most can say what they would get, and at least one opens the proof link unprompted. If nobody opens it, keep the sentence and cut the table.

**For A to beat B** it must match B on the first two and do better on the third. A tie goes to B.

This can show that the facts are findable. It cannot show stars or installs.

## Not verified

- Any effect of either shape on stars or installs.
- Names plus table, and the narrow version. Neither has been shown to a reader.
- How a table renders and reads on a real phone, or in X's in app browser.
- The three audit findings I cite. I read the audit and saw the old number still in file 1. I did not reopen the PDF or recompute the number.
- What a run costs in time or tokens. I found no measurement in files 1 to 7.
- Human reaction of any kind. All reader results are from AI readers, 4 per version.
