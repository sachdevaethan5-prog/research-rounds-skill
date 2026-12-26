# Audit of files 1 to 4

Done 2026-12-26. File 1 = `1-popular-vs-ignored.md`, file 2 = `2-published-evidence.md`, file 3 = `3-what-people-say.md`, file 4 = `4-live-test.md`.

## Bottom line

- The numbers mostly hold. File 1's headline and table recompute exactly from the saved rows, except one cell (507 should be 502). File 4's headline holds.
- One source was misread: the study's strongest factor is how popular a repo's topics are, not whether it has topic tags.
- One inference does not follow: distrust of stars does not show that 0 stars is harmless.
- No file tested a real output excerpt, so "proof first" is the less tested of the two shapes.
- Not covered at all: whether the install command works, and how a text skill's output should look on the page.

## 1. Contradictions

| # | Conflict | Settled |
|---|---|---|
| 1 | **Length.** Popular pages are far longer (file 1, lines 7, 122). Keep it short (file 3, lines 9, 68). | Not a real conflict. File 1 counts the whole README. File 3 speaks of the opening. In study B (file 2, lines 30 to 31) the large raw length gap shrinks to 0.047 importance with controls (checked in the PDF). Keep the first screen short. Total length is free and unproven either way. |
| 2 | **Picture.** A large gap that holds among small authors (file 1, line 123). Not significant once controlled, do not force one (file 2, lines 31, 133). | Both are correct descriptions. Study B: images importance 0.01, p 0.22 (checked). Study C: images go with popularity (file 2, line 36). File 1's count includes logos and banners. No evidence that adding a picture helps. |
| 3 | **Where install goes.** Winners put more words above it, 174 vs 134 (file 1, line 129). Put it at the very top (file 2, line 127). Output, then install (file 3, lines 81 to 83). | Unsettled. File 1's number rises with page length, as it says. The dwell study behind file 2's lesson 3 is about leaving general web pages, not about order of parts (checked). File 3 calls its order a judgment (line 88). Nobody tested order with the same parts. |
| 4 | **0 stars.** "0 stars is not fatal with these readers" (file 3, line 67). 73% consider the star count (file 2, line 74). Some judge by popularity (file 3, line 72). | File 3's line is not supported. See section 3. |
| 5 | **First screen.** File 4 treats about 130 words of README as the first screen. File 2 (lines 9, 95) says a phone shows no README text. | File 2 is right. Rerun on [norma-design-code](https://github.com/lvsiba-pixel/norma-design-code) at 390 wide: the README title starts about 940 px down, below an 844 px screen. That is one page in an emulated phone, not X's in-app browser. File 4's results describe the first screen of README after a scroll, or on desktop. It admits part of this (lines 126, 130). |
| 6 | **Example output.** Winners show it more (file 1, line 125). "None found either way" (file 2, line 134). Show a real one high up (file 3, line 69). Not tested (file 4, line 112). | No conflict, but the support is thin: 14 vs 14 hand coded pages by one coder who knew the group, plus 4 comments of 100. |

## 2. Unverified claims that could change the decision

Ranked. Ones that could not change it are left out (Blincoe 2016, the news accounts of X cards beyond item 1, the fake star and malware totals).

1. **What an X link card shows today, and how large on a phone** (file 2, lines 104 to 105, 148). Decides whether a custom preview image is worth part of the afternoon and what text goes on it. Settles it: the preview in X's own composer, which needs the account holder. Third party 2026 pages found in one search disagree with each other. No current X document was found.
2. **What a phone visitor from X sees first** (file 2, line 150). Settles it: opening the repo link from inside the X app on a real phone.
3. **Whether X ranks posts with links lower** (file 2, line 148). This changes the post, not the page, but if the link goes in a reply the card matters less. Primary source: [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) (pushed 2026-12-24). A quick look at `home-mixer/params/param.rs` shows a positive weight for opening a link (0.2) and no URL penalty by name. This was a text search of one file, not a reading of the ranking code, so it stays open.

Reddit items are all (U). Five were reopened and matched the archive. Reddit is 17 of the 28 security comments and 11 of the 16 "read the files" comments, so without Reddit, AI written prose (16) would rank above security (11). The page advice would not change, so it is not ranked.

## 3. Recompute and source checks

### File 1: recomputed from `data/compare/all.json` and `codes.json`

This checks the arithmetic on saved rows. GitHub was not read again.

**Held:** 32 popular and 62 + 62 comparison; median words 1,154 vs 452 and 501.5; picture 53% vs 16% and 19%; output shown 9 of 14 vs 3 of 14; words to type 14 vs 8; stated limit 4 vs 4; subset 1, 6 and 3 of 10; GIF or video 12% vs 0% and 2%; install 94% vs 87% and 81%; words before install 174 vs 134 and 142; badges 38% vs 15% and 24%; license at launch 72% vs 47% and 63%; topics 84% vs 13% and 53%; link card 34% vs 3% and 6%; followers 1,953 vs 10 and 9; older repo with 100+ stars 18, 15, 6; median stars 17 and 2; 22 repos with 0 stars; 2 and 5 long pages with picture and install that stayed under 25 stars; small author rows except one cell; one-skill subset 58% and 1,225 words.

**Wrong:** line 97, median words for small authors in draw B. Old 507, right 502 (501.5, n = 56). 507 is the figure for the "under 500 followers" cut in `report2.py`.

"About 2.3 times longer" uses the closer comparison draw. Against draw A it is 2.55. Fine as stated.

The three named example links: caveman has before and after ahead of install; i-have-adhd ends its pitch with the quoted line; frontend-slides is 563 words with no picture.

### File 4: rescored from `data/readers/`

**Held:** "does" 12 of 12; "in hand" fully right 2 of 12; "type" 5 right and 7 can't tell; install 5, 1, 6; scroll on 21 of 21; Cloudflare "in hand" 0 of 3 in A, 0 of 3 in B, 3 of 3 in C; 7 of 12 screens had no usage and 6 no install.

**Inconsistent (lines 39 to 46):** "in hand" was scored two ways. The humanizer and academic answers that said the screen did not say were marked "can't tell". The planning-with-files, prompt-master, last30days, hallmark and pixelfx answers that said the same were marked "partly". Counting every such answer as "can't tell": old 2 right, 8 partly, 2 can't tell; stricter 2 right, 3 partly, 7 can't tell. The headline does not move.

The doubt counts (12, 11, 7) were not rescored.

Note on "0 of 3 to 3 of 3": version C added file names, not a sample. It shows that naming outputs works for readers that read every word. It says nothing about an excerpt.

### File 3: permalinks

The totals hold: 100 comments, 47 HN, 33 Reddit, 20 GitHub, and every theme count matches its list. 10 are starred as self promotion.

Opened and matched: HN items [50992969](https://news.ycombinator.com/item?id=50992969), 50994771, 47090757, 50097186, 48016405, 49290941, 49116273, 49703665, 48132398, 50997495, 47263702, 49439907, 48417097, 46609717, 50992330, 51016793, 50042668; GitHub caveman 887 and 504, taste-skill 211 and the maintainer reply, mattpocock/skills 1587, superpowers 446; Reddit via Pullpush `of8fwfh`, `oe04lod`, `op4j7kr`, `p4te4wk`, `os721d2`; the [JFrog post](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) (about 10,000, and the "3/3 Pass" badge story).

**Quotes:** none found wrong.

**Claims to correct:**
- Line 67. Old: "0 stars is not fatal with these readers." Right: some readers distrust stars; this shows nothing about how a 0 star repo is received. The [cited comment](https://news.ycombinator.com/item?id=48016405) is doubt about a very popular repo's stars.
- "Show an example of the output" (4) is weaker than it looks. [49290941](https://news.ycombinator.com/item?id=49290941) and `os721d2` are about skills. 50042668 is about documentation in general. `p4te4wk` is advice to someone building a skill directory.
- "What calms people" (line 40) quotes a project's own launch post ([47263702](https://news.ycombinator.com/item?id=47263702)). It is an author's pitch, not a reader saying they were calmed. File 3 does label it self-reported.

### File 2: sources

| Source | Result |
|---|---|
| [Fang 2022](https://cmustrudel.github.io/papers/fang2022twitter.pdf) | Held: 44,544 tweets, about 7%, median 9, 38% fewer for contributor bursts, 11% for doubling, hashtags negative. |
| [Liu 2022](http://individual.utoronto.ca/klyons/files/2022-ReadMe.pdf) | Held: effect sizes, 9 vs 2 stars, 58.2% vs 29.1%, one-committer repos removed. |
| [Wang 2023](https://petertsehsun.github.io/papers/jss_2023_readme.pdf) | **One wrong**, below. Held: 756 and 810, Cliff's deltas, license 0.22, lists 0.16, length 0.047, images 0.01 p 0.22. |
| [Venigalla 2022](https://arxiv.org/html/2206.10772v1) | Held: images go with popularity, animations and video do not. |
| [Borges 2018](https://arxiv.org/pdf/1811.07643) | Held: 73% of 777, median 0 followers for viral owners, 3,067 and 2,723. |
| [He, fake stars](https://arxiv.org/pdf/2412.13459) | Held: quote, 16.66%, 18,617 repos, 3.81 million. |
| [Liu, White, Dumais](https://www.microsoft.com/en-us/research/wp-content/uploads/2010/10/dwelltime.pdf) | Held: 205,873 and 98.5%. |
| [Kraishan 2025](https://arxiv.org/pdf/2511.04453) | Held: 138, 121, 289, README length secondary. |
| [GitHub social preview doc](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview) | Held. |
| Phone view | Held on the one page rerun. |

**Wrong:** line 31, "the biggest factors were topic tags (0.49)". The variable is "Avg Tag", the average tag popularity score: the number of GitHub repos that carry each of a repo's tags. So 0.49 says that repos on popular subjects are more popular. It does not say adding tags matters. This removes most of the support for lesson 7 (line 131). Topics are still cheap to add; [GitHub says](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) they help people find repos.

## 4. Gaps

What an open source launch expert would know that no file covers well:

1. **Does the install command work, and which should be first?** For a single skill repo: what do `npx skills add`, `gh skill install`, the Claude Code plugin marketplace and a plain copy each need in the repo layout, which agents does each reach, which can pin a tag or commit, and what does each send home? File 3 counts 14 install complaints and nothing checks a command.
2. **Does a new repo get listed anywhere without extra work?** How does a skill appear on skills.sh or a plugin directory, and does the page need anything for it? Stars from one post are not the only path to readers.
3. **How does a text skill show its output?** This is the plan's third question and it is mostly open. Among popular pages with no visual output, what exactly is shown (before and after, transcript, excerpt of a produced file, file names), how long, and how far down? File 1's "output shown" mixes visual and text skills.
4. **License as permission, not as a star factor.** Files disagree only in emphasis, but the page order in file 3 omits it and file 4 gives it no space. [GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository): without a license "no one may reproduce, distribute, or create derivative works from your work." Settled: add one on day one. No wave needed.
5. **What should the About line say?** It is the one line a phone visitor sees, and no file looked at how good ones are written or how long they can be before the link title cuts them.
6. **How will anyone know whether the page worked?** GitHub's Traffic tab (referrers, views, clones) keeps a short window. No file mentions saving it after the post.
7. **No human has read a page.** Three to five people shown the draft would test what file 4 cannot.

Coverage cut short: reddit.com refused reads (archive used); developer.x.com refused (HTTP 402) and no X card document found; Discord, X replies and GitHub Discussions not searched; no README eyetracking found; file 4 had no phone view and no real images; the popular group's selection rule is unknown; long READMEs in file 1 were hand read in part; launch dates in file 4 not checked against repo history.

## 5. Counter-evidence against each page shape

### A: proof first (sentence, real output and what you get, then install)

- No study shows an example matters; code blocks were not significant under controls (file 2, line 134).
- A real excerpt has never been tested (file 4, line 129). Only file names were.
- Only 4 of 100 comments ask for an example, and 2 of those are clearly about skills.
- An excerpt pushes install and the words to type down. File 4's clearest failure is that real pages left these off the first screen (line 92).
- A long excerpt risks the "wall of text" complaint ([caveman 887](https://github.com/JuliusBrussee/caveman/issues/887)).
- On a phone the excerpt is below the first screen anyway.
- My inference, not tested: excerpted agent output may read as AI written text, the second largest complaint (17).
- The hand coded 9 of 14 is small, one coder, not blind, and audience differs hugely (median followers 1,953 vs about 10).

### B: install first (sentence, install command and words to type, then the rest)

- Readers given description and install could not say what they would have: 0 of 3 (file 4, version A; A had no words to type).
- Every page drew doubt about unproven claims, 12 of 12 (file 4, line 57). B puts the ask before the proof.
- Security is the largest theme and 16 comments say read the files before installing. A command on top invites the step they warn against.
- "show me an example of the thing you are making in the README" ([49290941](https://news.ycombinator.com/item?id=49290941)).
- Winners had more words above install, not fewer (file 1, line 129; confounded by length).
- Nearly everyone has an install command, so it does not separate winners (file 1, line 128).

Against both: the study with the strongest design found outside attention matters, and no study can say how much the page matters (file 2, lines 8, 140). The two shapes differ only in order, and nothing here tests order.

## 6. Next wave

Two briefs. Both can change what goes on the page.

**Brief 1: install line. Output `6-install-path.md`.** For a repository holding one skill (a SKILL.md plus a few files), read the primary docs and source of the skills CLI and skills.sh, `gh skill`, the Claude Code plugin marketplace and the Agent Skills specification. Answer: what repo layout and files does each route require; which agents does each reach; what exact command installs only this skill; can it pin a tag or commit; how is it removed; what is sent home; does installing through it list the repo anywhere; how long may the skill description be. Recommend one first command and one manual fallback. Quote the docs, date each link, install nothing and mark every command "not run here".

**Brief 2: showing text output. Output `7-showing-output.md`.** Start from the saved launch READMEs in `data/launch/` and `data/compare/`. Pick those whose skill produces text or process, popular and ignored. For each record what is shown (before and after, transcript, file excerpt, file names, nothing), its length in lines, what sits above it, and whether it looks real (says how it was made, links the full file). Then draft two or three excerpt formats that fit within about one phone screen and state which evidence supports each. Say plainly where the count is too small. Use no invented output: show the format with a placeholder.

Leave X card display and the phone check to the owner (section 7). They take minutes and no agent can do them without the account.

## 7. Questions only the owner can answer

1. What does the skill do, what does it write, does it run scripts, use the network or need a key, and what does a run cost?
2. Do you have one real run whose output you can publish unedited, rough edges included? Is there private data in it? This decides whether shape A is possible.
3. Which agents and operating systems have you actually installed and run it on?
4. Do you type a command to start it, or does the agent pick it up from a normal request? What exact words worked?
5. What does it not do well?
6. Which license?
7. Will the link be in the post itself or in a reply, and will the post carry its own image or video?
8. Will you paste the link into the X composer without sending, and open the repo from the X app on your phone, to settle items 1 and 2 of section 2?
9. Can three to five people who have not seen it read the draft before the post?
