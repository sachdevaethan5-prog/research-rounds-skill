# Live test: what a stranger understands from the first screen

Run on 2026-12-26. The readers were AI models (Claude Haiku), not people.

## Headline

- All 12 first screens got "what does this do" right. That part is not the hard one.
- "What would I have in hand?" was fully right on only 2 of 12, and "what do I type?" on 5 of 12.
- Readers knew what to type only when the screen showed it. Naming the output files took Cloudflare from 0 of 3 to 3 of 3 on "what would I have".
- Every page drew doubt about claims with no proof. All 21 readers said they would scroll on, so this test cannot say what makes people leave.
- For a text or process skill: one line on what it does, the command, and the names (or a real piece) of what it produces.

## Setup

- 12 READMEs from each repo's first days, all English. 8 produce text or process, 4 produce something visual.
- Each was cut to about the first 130 words of rendered text. Images became a one-line note. Fame was removed (a thank-you for stars in one, a request for stars in another).
- One fresh reader per page, six questions, told to answer "can't tell" when the text did not say.
- Answers were scored by me against the full README. "Partly" means the right kind of thing with the specifics missing or hedged.
- No page addressed AI models with instructions aimed at these readers. Several contain example prompts, which were treated as data.
- Raw screens and answers are in `data/readers/`.

## Round 1: 12 pages, one reader each

| Page | Does | In hand | Type | Install |
|---|---|---|---|---|
| [humanizer](https://github.com/blader/humanizer) | right | can't tell | right | right |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | right | partly | can't tell | can't tell |
| [superpowers](https://github.com/obra/superpowers) | right | partly | right | right |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | right | partly | can't tell | right |
| [prompt-master](https://github.com/nidhinjs/prompt-master) | right | partly | can't tell | right |
| [academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | right | can't tell | can't tell | can't tell |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | right | partly | can't tell | partly |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | right | right | right | can't tell |
| [hallmark](https://github.com/Nutlope/hallmark) (visual) | right | partly | right | can't tell |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) (visual) | right | partly | can't tell | can't tell |
| [brag](https://github.com/latent-spaces/brag) (visual) | right | right | right | right |
| [pixelfx](https://github.com/patch-gg/pixelfx) (visual) | right | partly | can't tell | can't tell |

| Question | Right | Partly | Wrong | Can't tell |
|---|---|---|---|---|
| What does it do | 12 | 0 | 0 | 0 |
| What would you have | 2 | 8 | 0 | 2 |
| What would you type | 5 | 0 | 0 | 7 |
| How do you install | 5 | 1 | 0 | 6 |
| What would you doubt | not scored: an opinion, counted by theme below | | | |
| Would you scroll on | 12 said yes | | | |

**What went with right answers**

- **Type:** all 5 right answers had a command or an example prompt on screen. The other 7 screens had none. One of the 5, i-have-adhd, names its command inside a normal sentence, so a code block is not required.
- **In hand:** the two right answers came from screens that say concretely what changes. brag names the folder and video file it writes. i-have-adhd lists how replies will look.
- **Install:** right or partly only where install steps were on screen. last30days was partly because its API key step fell below the cut.
- **Does:** every page opened with or near a plain sentence saying what the thing is. Nothing to compare against, since none failed.

**Doubts (number of pages whose reader raised it)**

- A claim with no proof or no example: 12 of 12.
- Who made it, licence, or whether it is safe to install: 11.
- Cost, data, keys, or what it changes in my setup: 7.

Borrowed fame did not settle trust. On the planning-with-files line about a $2 billion acquisition, the reader wrote that the claims are ones "the page doesn't back up, and they're there to sell the plugin". The Cloudflare reader called the link to Cloudflare's own harness "a claim I can't check from this screen".

Images: the pixelfx reader said "The live preview grid is concrete". The diagram-design and hallmark readers said their pictures were illustration or showcase, not proof. Readers got notes, not pictures, so this is weak.

## Round 2: order test on the Cloudflare page

Three versions from the README's own sentences (the install line lightly framed), 3 fresh readers each:

- **A:** what it does, then install.
- **B:** the problem, then what it does. The README has no real problem sentence. The nearest is its rules, starting "Only report what you can exploit".
- **C:** what it does, then the output files it describes. The README shows no sample output, so this is a description of output, not a sample.

| Version | Does | In hand | Type | Install | Scroll on |
|---|---|---|---|---|---|
| A | 3 right | 3 can't tell | 3 can't tell | 3 right | 3 yes |
| B | 3 right | 3 can't tell | 3 can't tell | 3 can't tell | 3 yes |
| C | 3 right | 3 right | 3 can't tell | 3 can't tell | 3 yes |

What changed:

- **C fixed "what would I have".** All three listed `REPORT.md`, `FINDINGS-DETAIL.md` and `findings.json`. Nobody in A or B could.
- **B changed tone, not understanding.** All three B readers said something kind about the rules ("sound careful", "more specific than most", "sound credible"). All three also wanted an example.
- **A got install right** because A is the only version that had it.
- **Nobody could say what to type,** in any version, although the README has a one line answer: `security audit this codebase`. It sits below the first screen.
- C raised one new doubt: two readers noticed it writes into the home folder by default.

This tests what is on the screen more than the order of it, since the three versions do not carry the same parts. The one order finding: putting the rules ahead of the description did not stop anyone understanding what it does.

## Round 3: looking for evidence against

- **The "type" and "install" findings are close to circular.** A reader told to say "can't tell" cannot know a command that is not there. The useful part is how many real launch pages left it off: 7 of 12 had no usage and 6 had no install steps in the first screen.
- **"In hand" depends on my scoring.** Right means naming the thing. A looser scorer would move several "partly" to "right". The order test is the cleaner evidence: same page, same scorer, 0 of 6 against 3 of 3.
- **All yes on scrolling is not evidence of a good page.** Models tend to be agreeable and were asked to read a page they were handed.
- **Contamination:** the Round 1 readers ran with some unrelated house rules in context, and 2 of 12 mentioned one about install paths. Those sentences are cut from the raw file. Round 2 readers were told to ignore any such rules and none mentioned one. No score depends on it.
- **The cut itself caused some doubts** ("the quote is cut off"). A real screen also ends somewhere, but not at exactly 130 words.

## Round 4: recount

Rechecked the per question answers against the saved raw files. No score or finding changed, so I stopped.

## What this cannot show

AI readers read every word, do not skim, do not get bored, and have no memory of the post that sent them. So the test shows whether the information is there to be understood. It cannot show whether a person notices it, cares, stars or installs, or what a picture does to them.

## First screen elements

| Element | What it answered | Earns a place? |
|---|---|---|
| One plain sentence on what it does | "Does", 12 of 12 | Yes, first |
| Command or example prompt to type | "Type", 5 of 5 where present | Yes |
| Names of what it produces, or a behaviour list | "In hand"; 3 of 3 in version C | Yes. For a skill with no pictures this is the thing to show |
| A real sample of output | Not tested. 12 of 12 doubted unproven claims | Yes if real and short. Inference, not measured |
| Install command | "Install" | Yes, if short. Long manual steps can sit lower |
| Rules or principles the skill follows | Made it sound careful (B, 3 of 3) | Maybe, one or two lines. Does not replace an example |
| Requirements, cost, what it touches | Would answer doubts on 7 of 12 pages | One line if it spends money, needs keys or writes files |
| Licence and who made it | Doubted on 11 pages | No space needed if GitHub already shows it beside the file. Not tested |
| Famous names, big numbers, hype | Raised doubt | No |
| Picture of output (visual skills) | One reader found it concrete, two called it showcase | Untestable here. Not needed for a text skill |
| Badges | No reader mentioned them (one page had them) | Not on this evidence |
| Version table, doc index | Pushed usage off the screen on planning-with-files | No, move lower |
| Personal story | No answer used it | Lower down |

## Not verified

- No human readers. Everything here is one model, one reader per page in Round 1 and three per version in Round 2.
- Real GitHub pages show the repo name, the About line, a file list and the licence before or beside the README. Readers saw only README text, so the true first screen may hold less of it than 130 words.
- "Launch week" rests on the dated snapshot files used. I did not check each against its repo history.
- Image notes came from the current repo files for diagram-design, brag and pixelfx. The four hallmark images were no longer at their old paths, so their alt text was used. The prompt-master banner did not load.
- A real sample of output was never tested against a list of file names.
- Phone screens, which show far less than 130 words, were not tested.
