# Do popular skill pages differ from ignored ones?

All data read from GitHub on 2026-12-26.

## Headline

- Yes. At launch, popular pages were about 2.3 times longer (median 1,154 words vs 452 to 502), more often had a picture (53% vs 16% to 19%) and, in a small hand sample, more often showed what the skill produces (9 of 14 vs 3 of 14).
- An install command and a stated limit do not separate the groups.
- Audience is a very large confounder: median owner followers are 1,953 vs about 10. Gaps in length and pictures remain among small authors, but only 7 popular repos qualify.
- None of this shows that a page feature causes stars. Several repos with no picture at launch became very large.

## Method

**Popular group.** 34 repos chosen earlier. Two are left out of the launch comparison: one whose first README described a different project, and one whose earliest usable README was 43 days old. That leaves 32. Three were created in late 2025, the rest in 2026. 19 of the 32 hold one skill (one or two skill folders, counting copies for different agents).

**Comparison group, rule.** The script is `data/compare/collect.py`.

1. For each month of 2026 in which popular repos were created (Jan to Jun, Sep, Oct), run two GitHub repository searches: `claude skill in:name,description stars:0..24 fork:false archived:false created:<month>` and the same with `agent skill`. One page of 100 each. Alternate the two result lists.
2. Skip any owner already used.
3. Keep a repo if its tree has exactly one distinct skill folder with a `SKILL.md`, its README at launch has over 100 words, and that README is no later than day 10.
4. Take the first ones that pass, twice the popular count for that month. Result: 62.

Search docs: https://docs.github.com/en/rest/search/search#search-repositories (2026-12-26). Search results change over time, so the saved list is `data/compare/ignored.json`.

**Launch README.** The last README commit within 10 days of repo creation, same rule for both groups.

**Ignored here means under 25 stars today.** It does not mean anyone judged the page.

## Round 1: script measurements

First draw of the comparison group (default "best match" order), 62 repos, against 32 popular.

- Large gaps: words, picture, repo topics, license, custom link card, followers.
- Small gap: install command (94% vs 87%).
- Reversed: the popular group put more words before the install command (median 174 vs 134).

Problem found: best match returns the better starred end of "under 25". Median stars in this draw were 17, and only 1 repo had 0. That is not the case of a brand new page with no stars.

## Round 2: hand coding

Random sample with a fixed seed: 14 popular, 14 comparison (7 from each draw, see round 3). One coder, not blind to group. Codes are in `data/compare/codes.json`.

- **Output shown:** the README displays something the skill produces (sample result, before and after, gallery, demo). A list of what it "can generate" does not count. Whether the example is genuine was not checked.
- **Words to type:** a literal command or sentence to give the agent after installing.
- **Stated limit:** a sentence on what the skill does not do, does badly, or costs to run.

| | Popular (14) | Comparison (14) |
|---|---|---|
| Output shown | 9 | 3 |
| Words to type | 14 | 8 |
| Stated limit | 4 | 4 |

4 of the 14 comparison READMEs did not name a skill in their first 600 characters (apps or tools that happen to contain a `SKILL.md`). Without them: output 1 of 10, words to type 6 of 10, limit 3 of 10. The direction holds.

Named examples from the popular sample, at their launch commit:

- Before and after examples near the top, then install: https://github.com/JuliusBrussee/caveman/blob/6a6c144f28c3329024df2a0279b9c89f27c2d191/README.md
- Before and after for a text-only skill, ending "No 600-word essay when you asked a yes/no question.": https://github.com/ayghri/i-have-adhd/blob/6b92a902b695f4fb778062a2073bf2ca2a6c34c5/README.md
- No picture, 563 words, commands to type, and it still grew (15,749 followers today): https://github.com/zarazhangrui/frontend-slides/blob/84d16176ed4b14caf312eb504404032bc3286034/README.md

## Round 3: a second comparison draw, looking for evidence against

Same rule, search sorted by "recently updated" instead of best match (`collect2.py`, `ignored2.json`). 62 repos, median 2 stars, 22 with 0 stars.

| | Draw A (best match) | Draw B (recently updated) |
|---|---|---|
| Picture | 16% | 19% |
| Median words | 452 | 502 |
| Custom link card | 3% | 6% |
| Badges | 15% | 24% |
| Repo topics | 13% | 53% |
| License today | 52% | 77% |

Length, picture and link card gaps survive. **The topics and license gaps do not hold steady**: they depend on how the comparison group was drawn.

Also against a simple story:

- In draw A, 2 of 62 repos had a picture, an install command and at least 1,000 words, and stayed under 25 stars. In draw B, 5 of 62.
- One sampled draw B README shares about three quarters of its lines with the launch README of https://github.com/blader/humanizer (84,490 stars) and has 6 stars (entry 6 in `ignored2.json`). It was created later and is derivative, so this is an illustration, not a test.

## Round 4: the audience confounder

Follower counts come from `GET /users/<owner>` (https://docs.github.com/en/rest/users/users#get-a-user, 2026-12-26).

| Owner | Popular (32) | Draw A | Draw B |
|---|---|---|---|
| Median followers today | 1,953 | 10 | 9 |
| Had an older repo that now has 100+ stars | 18 (56%) | 15 (24%) | 6 (10%) |

Followers today are partly a result of the success. The older repo check is a rough second proxy, and those stars may also have risen afterwards.

**Small authors only** (under 1,000 followers today and no older repo with 100+ stars):

| | Popular (7) | Draw A (47) | Draw B (56) |
|---|---|---|---|
| Picture | 5 of 7 | 13% | 20% |
| Median words | 1,079 | 452 | 507 |
| Custom link card | 1 of 7 | 4% | 7% |
| Badges | 3 of 7 | 17% | 23% |
| Repo topics | 6 of 7 | 9% | 48% |

So among small authors the length and picture gaps remain and the link card gap mostly disappears. Only 1 popular repo had under 100 followers. 7 winners cannot say how many small authors did the same things and got nothing. And "under 1,000" is still far above the comparison median of about 10.

The audience share of the gap cannot be put into a number from this data.

## Round 5: checks on the measurements

- The image rule first counted emoji pictures as images. Fixed, which lowered the popular picture share from 59% to 53%.
- License was first read as of today. Re-read from the file list at the launch commit (`license_at_launch.py`): popular **72%** (not 97%), draw A 47%, draw B 63%. A quarter of popular repos added one later. So today's page is not the launch page.
- Topics and custom link card have the same problem and have no history to check. Treat them as weak. The card field is `usesCustomOpenGraphImage`: https://docs.github.com/en/graphql/reference/objects#repository (2026-12-26).

This last round did change rows. It is the fifth and final round.

Some READMEs contain text addressed to AI agents. It was treated as data.

## Table

Popular = launch README, 32 repos. Comparison = draw A / draw B, 62 each. Hand coded rows use 14 and 14.

| Page feature | Popular at launch | Under 25 stars | What it can tell us | What it cannot |
|---|---|---|---|---|
| README length, median words | 1,154 | 452 / 502 | Big winners did not launch with stubs | That adding words helps |
| Any picture | 53% | 16% / 19% | Large gap, holds in both draws and among small authors | That it is a demo (logos and banners count). Half of winners is not all |
| GIF or video file | 12% | 0% / 2% | Rare in both | Much: tiny counts, and some video embeds may be missed |
| Skill output shown (hand) | 9 of 14 | 3 of 14 | Likely a real gap; text only output can be shown as before and after | Exact size; whether examples are genuine |
| Words to type shown (hand) | 14 of 14 | 8 of 14 | Winners told the reader what to say | Exact size; part of the gap is repos that are not really skills |
| Stated limit (hand) | 4 of 14 | 4 of 14 | No difference seen | That limits do not matter |
| Install command | 94% | 87% / 81% | Nearly everyone has one | It does not separate the groups |
| Words before install, median | 174 | 134 / 142 | Reverse of "install first": winners put more above it | That delaying install helps (their pages are longer) |
| Badges | 38% | 15% / 24% | Most winners had none | That badges help |
| License file at launch | 72% | 47% / 63% | Modest gap | Effect on stars |
| Repo topics (today) | 84% | 13% / 53% | Little: depends on the draw | Whether they were there at launch |
| Custom link card (today) | 34% | 3% / 6% | Most winners had none; gap shrinks among small authors | Whether it was there at launch |
| Owner followers, median (today) | 1,953 | 10 / 9 | The groups are very different people | How many followers they had at launch |

Raw data and scripts: `data/compare/` (`all.json` has one row per repo). Order to rerun: `collect.py`, `collect2.py`, `measure_both.py`, `measure2.py`, `extra.py`, `license_at_launch.py`; `report.py` and `report2.py` print summaries.

## Not verified

- Cause. This is a comparison of survivors with others, after the fact.
- Followers, topics and link card at launch. Only today's values exist here.
- Where each repo was first shared (X, Hacker News, a newsletter) and by whom. Probably the largest factor, not measured.
- Whether popular repos' stars are all organic.
- How the launch page looked rendered. Only the Markdown was read.
- Whether the launch commit date matches the day the repo became public. A repo can sit private first.
- The popular group's selection rule. It was picked before this work and is not a random draw of popular skills.
- Hand codes come from one coder who knew the group. Long READMEs were read in part (first screens plus keyword matched later lines).
- One skill per repo was enforced for the comparison group only. 13 of the 32 popular repos hold several. The one-skill popular subset looks much the same (picture 58%, median 1,225 words).
- Non English READMEs make word counts unreliable for Chinese and Japanese text, which is counted short.
