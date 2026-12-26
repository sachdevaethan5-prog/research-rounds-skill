# What people say before they install a skill

Researched 2026-12-26. Reading only.

## Headline

- 100 coded comments (47 Hacker News, 33 Reddit, 20 GitHub). Security is the biggest theme (28), then distrust of AI written READMEs (17) and "read the files first" (16).
- What calms people: a few readable files they can check, a plain statement of what the skill runs and touches, and a way to remove it. A badge is weak: scanners both miss attacks and flag honest skills.
- Write the top of the README by hand, keep it short, show one real unpolished output, and make only claims the repo can show.
- Counter-evidence: some judge by popularity or author (3) or hand the link to their agent (2). Stars are also distrusted (5). Counts come from a searched, hand-picked sample, not a survey, and many AI prose complaints are about READMEs in general, not only skill READMEs.

## Rounds

### Round 1: broad survey
- Hacker News stories and comments since late 2025 through the Algolia API (https://hn.algolia.com/api, 2026-12-26). About 2,400 comments pulled, then filtered by keyword.
- GitHub issue search on well known skill repos with `gh` (read only, 2026-12-26).
- Web search found mostly blogs and scanner pages and no usable Reddit threads. Those pages were not counted.
- First reading: security, "read the SKILL.md", and complaints about AI written READMEs.

### Round 2: issues, long threads, Reddit
- Read issue bodies and comments, and longer HN threads: 4k malicious skills (https://news.ycombinator.com/item?id=50992330, 2026-12-21), Agent Skills (https://news.ycombinator.com/item?id=46871173, 2026-02-03), the Simplified English skill (https://news.ycombinator.com/item?id=49114639, 2026-07-30).
- reddit.com refused automated reading (HTTP 403, 2026-12-26). Used the Pullpush archive (https://api.pullpush.io, 2026-12-26). It is a third party copy, so all Reddit items are (U).
- New: asks for real output, a way to uninstall, pinned versions and declared permissions.

### Round 3: read candidates in full, code them, look for the opposite
- Coded comments by theme. One comment can carry several themes.
- Searched for "README does not matter" and "polished README is fine". Found little: 2 comments defending a polished or AI README, 2 where the README is skipped, 3 who judge by popularity or author. One HN reader disliked AI prose so much they stopped reading (https://news.ycombinator.com/item?id=49439907, 2026-08-25); another says an AI README still beats the old three line placeholder (https://news.ycombinator.com/item?id=49703665, 2026-09-14).
- Nobody in the sample said a polished but human written README made them trust a skill less. The distrust is aimed at prose that sounds generated or salesy.

### Round 4: check at the source
- Re-fetched every table quote: HN from the official item API, GitHub from the GitHub API, Reddit from the same archive. All matched.
- Checked the malware story at the research post (JFrog, a security vendor, biased; 2026-12-21, updated to 12-24, https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/). It now puts the total at about 10,000 malicious skills, more than the "4k" in the HN title. It reports one repo that was clean at listing time, with a README showing "3/3 Pass" audit badges, before turning malicious.
- A skills.sh maintainer at Vercel confirmed the removals and wrote that a passing scan is not a guarantee (https://news.ycombinator.com/item?id=50997495, 2026-12-21).
- No theme changed. Stopped here.

## Security worry

- How much: a lot among people who talk about it. It is the largest theme. It does not mean most installers worry: searches for "trust" and "malicious" were part of the method.
- The worry is about instruction text as much as scripts. One commenter: skills inherit whatever the agent can do (https://www.reddit.com/r/ClaudeAI/comments/1r97vak/claude_code_skills_are_incredible_but_are_we/o6axt8s/, 2026-02-19, (U), has their own angle). Another reads every skill because text in it is followed with no permission prompt (https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy1zef0/, 2026-07-17, (U)).
- What calms people, from the comments: readable Markdown they can check in a few minutes; "no build step, no runtime, no API calls" (self-reported by a project author, https://news.ycombinator.com/item?id=47263702, 2026-03-05); a stated list of network, file and permission access; a commit or tag to pin; a short SECURITY.md (two maintainers added one after being asked: https://github.com/Leonxlnx/taste-skill/issues/211, https://github.com/mvanhorn/last30days-skill/issues/565).
- What hurts: scanner warnings on the install path, which some authors and users say are false alarms (https://github.com/JuliusBrussee/caveman/issues/1464, 2026-11-04), and ads inside the README, which a scanner flagged on one popular skill (https://github.com/blader/humanizer/issues/386, 2026-12-14).

## What issues say is wrong with READMEs, mostly installing

- The command does not say which file or step: "What `install.sh`?" (https://github.com/JuliusBrussee/caveman/issues/343, 2026-05-07).
- A one skill install command installs everything (https://github.com/mattpocock/skills/issues/1012, 2026-09-02).
- No way to install the reviewed commit (https://github.com/mattpocock/skills/issues/1587, 2026-12-13).
- README promises a host that setup does not install (https://github.com/garrytan/gstack/issues/2826, 2026-09-07).
- No uninstall steps (https://github.com/garrytan/gstack/issues/801, 2026-04-04).
- No simple "how do I install it" (https://github.com/mattpocock/skills/issues/10, 2026-03-18; fixed by editing the README).
- No privacy statement (https://github.com/JuliusBrussee/caveman/issues/504, 2026-06-10).
- Install works but the user cannot tell the skill is firing (https://github.com/obra/superpowers/issues/446, 2026-02-09).
- Title search on 2026-12-26 also shows many failures tied to one OS or one agent. So list only hosts you have tried.

## Table

| Theme | Count | One real quote | What it means for the page |
|---|---|---|---|
| Security worry about other people's skills | 28 | "There is zero reason to install untrusted text from a random git repo." ([2026-12-21](https://news.ycombinator.com/item?id=50992969)) | Keep it to a few plain files. Link SKILL.md near the top and say how long it takes to read. |
| README reads as AI written, so it loses trust | 17 | "An unlabeled AI readme is almost worse than nothing!" ([2026-02-20](https://news.ycombinator.com/item?id=47090757)) | Write the opening by hand. No slogans, no emoji rows, no "it is not X, it is Y". |
| Read the files before installing | 16 | "Don't install anything that looks neat from the title or readme." ([2026-04-09 (U)](https://www.reddit.com/r/ClaudeCode/comments/1sgx2oj/build_vs_reuse_claude_skillsagent/of8fwfh/)) | The page's job is to get them into the files. List every file with one line each. |
| Install or uninstall steps wrong, missing or unclear | 14 | "I've tried setting up a few that just didn't work when following instructions" ([2026-10-14](https://news.ycombinator.com/item?id=50097186)) | One tested command plus manual copy. Name only hosts you ran it on. Add uninstall. |
| Skip strangers' skills: write or rebuild your own | 11 | "I don't trust skills from the wild for many reasons, including security." ([2026-12-21](https://news.ycombinator.com/item?id=50994771)) | Give a reason to take this one: what was learned from real use that a prompt would miss. |
| Say what it touches: network, files, permissions, hooks | 10 | "it's completely unclear to me if the tool will phone home when used" ([2026-06-10](https://github.com/JuliusBrussee/caveman/issues/504)) | Short "What it touches" block: scripts, network, files written, permissions. |
| Claims bigger than the repo can show | 8 | "you're right that the README undersold it." ([2026-12-04](https://github.com/Leonxlnx/taste-skill/issues/211#issuecomment-7402329968)) | (Maintainer reply on network use.) State only what you checked, and state limits. |
| Where is the proof it works (evals, real runs) | 6 | "how do you know it produces better result than /create-skill ?" ([2026-05-14](https://news.ycombinator.com/item?id=48132398)) | Show one real comparison if you have it. If not, say it is untested. Never stage one. |
| Stars distrusted | 5 | "I no longer trust gh stars" ([2026-05-04](https://news.ycombinator.com/item?id=48016405)) | 0 stars is not fatal with these readers. Do not add star widgets or borrowed badges. |
| Too long, or unclear what it is | 5 | "Currently, it's a wall of text. I have no clue what to install and what it does." ([2026-08-20](https://github.com/JuliusBrussee/caveman/issues/887)) | First screen: what it does, for whom, how to install. Everything else lower. |
| Show an example of the output | 4 | "show me an example of the thing you are making in the README." ([2026-08-13](https://news.ycombinator.com/item?id=49290941)) | Put a real output excerpt high up. For text skills this is the screenshot. |
| Updates can change it: version or commit to pin | 4 | "Be careful with updates." ([2026-04-09 (U)](https://www.reddit.com/r/ClaudeCode/comments/1sgx2oj/build_vs_reuse_claude_skillsagent/of8fwfh/)) | Tag v1 and show the pinned install. |
| Skills in general are doubted | 4 | "Snake oil." ([2026-06-05](https://news.ycombinator.com/item?id=48417097)) | Do not sell. Say the one job it does and when not to use it. |
| Judge by popularity or a known author | 3 | "kinda have to go off how popular they are" ([2026-04-02 (U)](https://www.reddit.com/r/ClaudeAI/comments/1sapnyb/these_10_github_repos_completely_changed_how_i/oe04lod/)) | Cannot be fixed on the page. A real name, commit history and answered issues help. |
| A polished or AI README is fine | 2 | "The readme looks to me concise and correct." ([2026-07-30](https://news.ycombinator.com/item?id=49116273)) | Short and correct passes, even if a model helped. |
| README skipped: hand the link to the agent | 2 | "give codex the link and tell it to install that skill" ([2026-06-01 (U)](https://www.reddit.com/r/codex/comments/1ttmed7/using_caveman_skill_with_codex/op4j7kr/)) | Make the repo installable by an agent: clear layout, plain install steps. |
| After install, is it even running? | 2 | "I followed all the steps and I can't really know if it's doing anything different" ([2026-02-09](https://github.com/obra/superpowers/issues/446)) | After install: "type this, you should see that." |

Also heard once or twice, not counted as themes: a real task trace beats documentation ("it was seeing a real task trace", https://www.reddit.com/r/ClaudeCode/comments/1u8aggq/what_proof_would_make_you_trust_a_reusable_claude/os721d2/, 2026-06-17, (U), in a thread started by a marketplace builder), and benchmarks in a README can be noise for a first time user (https://news.ycombinator.com/item?id=47151293, 2026-02-25).

## Suggested page order from this evidence

1. One sentence in your own words: what it does and for whom.
2. A real output excerpt.
3. Install (one command and manual copy), then a first thing to type.
4. What it touches, the file list, uninstall, pinned version.
5. Limits and when not to use it.
6. Wait: badges, star history, translations, benchmarks you have not run.

This order is a judgment from the comments. No one in the sample tested page order.

## All coded comments

Permalink and date for each. Reddit items are (U). * marks a commenter promoting their own tool or project.

**Security worry about other people's skills (28)**

- 2025-11-04 https://www.reddit.com/r/ClaudeCode/comments/1oncjvx/claudepluginsdev_registry_now_includes_more_than/nn0wou4/
- 2025-11-29 https://www.reddit.com/r/ClaudeCode/comments/1p8qz7v/the_frontenddesign_plugin_from_anthropic_is/nrdvwg2/
- 2026-01-14 https://www.reddit.com/r/ClaudeAI/comments/1qcj27k/what_is_the_most_recommended_website_for_browsing/nzo5hal/
- 2026-01-14 https://www.reddit.com/r/ClaudeAI/comments/1qcf8mu/i_built_an_opensource_alternative_to_claude/nzhr4u7/
- 2026-02-02 https://www.reddit.com/r/ClaudeAI/comments/1qtwqmr/i_built_a_claude_skills_directory_so_you_can/o3629ef/
- 2026-02-17 https://news.ycombinator.com/item?id=47055153
- 2026-02-19 https://www.reddit.com/r/ClaudeAI/comments/1r97vak/claude_code_skills_are_incredible_but_are_we/o6axt8s/*
- 2026-03-03 https://www.reddit.com/r/ClaudeAI/comments/1rjzurn/i_stopped_installing_mcp_servers_from_random/o8h12f2/*
- 2026-03-03 https://www.reddit.com/r/ClaudeAI/comments/1rjzurn/i_stopped_installing_mcp_servers_from_random/o8hmhj7/*
- 2026-03-11 https://news.ycombinator.com/item?id=47337063
- 2026-03-15 https://www.reddit.com/r/ClaudeCode/comments/1rurll8/i_built_a_review_and_discovery_site_for_ai_agent/oans69v/*
- 2026-03-18 https://www.reddit.com/r/ClaudeAI/comments/1rx9h5m/i_built_a_trust_layer_for_mcp_servers_with_my/ob5yuwy/*
- 2026-04-09 https://www.reddit.com/r/ClaudeCode/comments/1sgx2oj/build_vs_reuse_claude_skillsagent/of8fwfh/
- 2026-04-23 https://www.reddit.com/r/ClaudeAI/comments/1sq7f98/need_help_creating_an_inventory_system_using/ohrq60x/
- 2026-05-03 https://www.reddit.com/r/ClaudeAI/comments/1t2j49z/upskill_skill_registry_your_agent_consults_before/ojon36j/
- 2026-06-03 https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/333
- 2026-06-13 https://news.ycombinator.com/item?id=48521808
- 2026-06-14 https://www.reddit.com/r/ClaudeAI/comments/1u4gh16/the_state_of_things_claude_fable/orntkjb/
- 2026-06-15 https://github.com/mvanhorn/last30days-skill/issues/565
- 2026-07-16 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy06zpq/
- 2026-07-17 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy1zef0/
- 2026-07-20 https://www.reddit.com/r/ClaudeAI/comments/1sly3jm/built_with_claude_project_showcase_megathread/oynnlxy/*
- 2026-12-07 https://github.com/Leonxlnx/taste-skill/issues/251
- 2026-12-14 https://github.com/blader/humanizer/issues/386
- 2026-12-21 https://news.ycombinator.com/item?id=50993040
- 2026-12-21 https://news.ycombinator.com/item?id=50994771
- 2026-12-21 https://news.ycombinator.com/item?id=50992969
- 2026-12-21 https://news.ycombinator.com/item?id=50997495

**README reads as AI written, so it loses trust (17)**

- 2025-08-26 https://news.ycombinator.com/item?id=45025081
- 2026-01-13 https://news.ycombinator.com/item?id=46609717
- 2026-02-20 https://news.ycombinator.com/item?id=47090757
- 2026-03-20 https://news.ycombinator.com/item?id=47463465
- 2026-04-22 https://news.ycombinator.com/item?id=47868508
- 2026-07-14 https://www.reddit.com/r/ClaudeAI/comments/1ok9v3d/i_tested_30_community_claude_skills_for_a_week/oxhl3w7/
- 2026-07-30 https://news.ycombinator.com/item?id=49116112
- 2026-07-30 https://news.ycombinator.com/item?id=49116675
- 2026-07-31 https://news.ycombinator.com/item?id=49127763
- 2026-08-19 https://news.ycombinator.com/item?id=49364373
- 2026-08-20 https://github.com/JuliusBrussee/caveman/issues/887
- 2026-08-25 https://news.ycombinator.com/item?id=49439907
- 2026-09-15 https://news.ycombinator.com/item?id=49711664
- 2026-10-14 https://news.ycombinator.com/item?id=50097186
- 2026-11-21 https://news.ycombinator.com/item?id=50587192
- 2026-12-01 https://news.ycombinator.com/item?id=50718528
- 2026-12-20 https://news.ycombinator.com/item?id=50973931

**Read the files before installing (16)**

- 2025-11-29 https://www.reddit.com/r/ClaudeCode/comments/1p8qz7v/the_frontenddesign_plugin_from_anthropic_is/nrdvwg2/
- 2026-01-14 https://www.reddit.com/r/ClaudeAI/comments/1qcj27k/what_is_the_most_recommended_website_for_browsing/nzo5hal/
- 2026-02-17 https://news.ycombinator.com/item?id=47055153
- 2026-03-03 https://www.reddit.com/r/ClaudeAI/comments/1rjzurn/i_stopped_installing_mcp_servers_from_random/o8h12f2/*
- 2026-03-03 https://www.reddit.com/r/ClaudeAI/comments/1rjzurn/i_stopped_installing_mcp_servers_from_random/o8hmhj7/*
- 2026-03-05 https://news.ycombinator.com/item?id=47263702*
- 2026-04-02 https://www.reddit.com/r/ClaudeAI/comments/1sapnyb/these_10_github_repos_completely_changed_how_i/oe04lod/
- 2026-04-09 https://www.reddit.com/r/ClaudeCode/comments/1sgx2oj/build_vs_reuse_claude_skillsagent/of8fwfh/
- 2026-05-06 https://www.reddit.com/r/ClaudeAI/comments/1t59vx4/can_creators_of_claude_skills_see_my_data_if_i/okck3b9/
- 2026-05-14 https://news.ycombinator.com/item?id=48135911
- 2026-06-14 https://www.reddit.com/r/ClaudeAI/comments/1u4gh16/the_state_of_things_claude_fable/orntkjb/
- 2026-07-07 https://www.reddit.com/r/ClaudeAI/comments/1upq56f/what_skills_are_even_good_nowadays/ow1y7ds/
- 2026-07-09 https://www.reddit.com/r/ClaudeCode/comments/1ur3l1k/fable_5s_underrated_superpower_it_yaps_less_and/owfl3vg/
- 2026-07-17 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy1zef0/
- 2026-11-09 https://news.ycombinator.com/item?id=50429921*
- 2026-12-13 https://github.com/mattpocock/skills/issues/1587

**Install or uninstall steps wrong, missing or unclear (14)**

- 2025-08-26 https://news.ycombinator.com/item?id=45025081
- 2026-03-18 https://github.com/mattpocock/skills/issues/10
- 2026-04-04 https://github.com/garrytan/gstack/issues/801
- 2026-05-04 https://news.ycombinator.com/item?id=48016037
- 2026-05-07 https://github.com/JuliusBrussee/caveman/issues/343
- 2026-06-15 https://www.reddit.com/r/ClaudeCode/comments/1u6gzs4/i_built_an_mcp_server_claude_code_skill_that/orsvpyw/*
- 2026-06-21 https://github.com/garrytan/gstack/issues/2069
- 2026-08-13 https://www.reddit.com/r/ClaudeAI/comments/1vn70nx/skill_make_narrated_demo_videos_of_your_web_app/p3f4jon/
- 2026-09-02 https://github.com/mattpocock/skills/issues/1012
- 2026-09-07 https://github.com/garrytan/gstack/issues/2826
- 2026-10-13 https://news.ycombinator.com/item?id=50082045
- 2026-10-14 https://news.ycombinator.com/item?id=50097186
- 2026-11-16 https://github.com/garrytan/gstack/issues/4405
- 2026-12-13 https://github.com/mattpocock/skills/issues/1587

**Skip strangers' skills: write or rebuild your own (11)**

- 2026-04-06 https://www.reddit.com/r/ClaudeCode/comments/1sdxt9p/skills_agents_build_or_install/oem1pwk/
- 2026-04-23 https://www.reddit.com/r/ClaudeAI/comments/1sq7f98/need_help_creating_an_inventory_system_using/ohrq60x/
- 2026-05-01 https://www.reddit.com/r/ClaudeAI/comments/1t179x9/claude_skills/ojeefqs/
- 2026-05-04 https://news.ycombinator.com/item?id=48016037
- 2026-05-06 https://news.ycombinator.com/item?id=48032541
- 2026-07-31 https://news.ycombinator.com/item?id=49126148
- 2026-08-10 https://www.reddit.com/r/ClaudeAI/comments/1vkjdlm/so_i_just_discovered_premade_skills_what_else_are/p2tyf2p/
- 2026-09-01 https://news.ycombinator.com/item?id=49529918
- 2026-12-21 https://news.ycombinator.com/item?id=50994771
- 2026-12-21 https://news.ycombinator.com/item?id=50992969
- 2026-12-21 https://news.ycombinator.com/item?id=51000226

**Say what it touches: network, files, permissions, hooks (10)**

- 2026-02-19 https://www.reddit.com/r/ClaudeAI/comments/1r97vak/claude_code_skills_are_incredible_but_are_we/o6axt8s/*
- 2026-05-06 https://www.reddit.com/r/ClaudeAI/comments/1t59vx4/can_creators_of_claude_skills_see_my_data_if_i/okck3b9/
- 2026-06-10 https://github.com/JuliusBrussee/caveman/issues/504
- 2026-06-15 https://www.reddit.com/r/ClaudeCode/comments/1u6gzs4/i_built_an_mcp_server_claude_code_skill_that/orsvpyw/*
- 2026-07-16 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy06zpq/
- 2026-07-17 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy1zef0/
- 2026-08-16 https://www.reddit.com/r/ClaudeCode/comments/1vqavrv/built_a_skill_that_audits_your_claudemd_and/p44imdo/
- 2026-10-22 https://news.ycombinator.com/item?id=50200710
- 2026-11-09 https://news.ycombinator.com/item?id=50429921*
- 2026-11-18 https://github.com/Leonxlnx/taste-skill/issues/211

**Claims bigger than the repo can show (8)**

- 2026-01-13 https://news.ycombinator.com/item?id=46609717
- 2026-04-06 https://github.com/JuliusBrussee/caveman/issues/18
- 2026-04-19 https://github.com/JuliusBrussee/caveman/issues/234
- 2026-05-03 https://www.reddit.com/r/ClaudeAI/comments/1t2j49z/upskill_skill_registry_your_agent_consults_before/ojon36j/
- 2026-06-17 https://www.reddit.com/r/ClaudeCode/comments/1u8aggq/what_proof_would_make_you_trust_a_reusable_claude/os721d2/
- 2026-07-08 https://news.ycombinator.com/item?id=48830978
- 2026-09-07 https://github.com/garrytan/gstack/issues/2826
- 2026-11-18 https://github.com/Leonxlnx/taste-skill/issues/211

**Where is the proof it works (evals, real runs) (6)**

- 2025-10-16 https://news.ycombinator.com/item?id=45610225
- 2026-05-14 https://news.ycombinator.com/item?id=48132398
- 2026-06-15 https://www.reddit.com/r/ClaudeCode/comments/1u6gzs4/i_built_an_mcp_server_claude_code_skill_that/orsvpyw/*
- 2026-06-17 https://www.reddit.com/r/ClaudeCode/comments/1u8aggq/what_proof_would_make_you_trust_a_reusable_claude/os721d2/
- 2026-07-08 https://news.ycombinator.com/item?id=48830978
- 2026-12-22 https://news.ycombinator.com/item?id=51016793

**Stars distrusted (5)**

- 2026-05-04 https://news.ycombinator.com/item?id=48016405
- 2026-06-04 https://news.ycombinator.com/item?id=48396188
- 2026-07-17 https://www.reddit.com/r/ClaudeAI/comments/1uyfssp/psa_claudeseo_115k_star_claude_code_seo_skill/oy1zef0/
- 2026-07-20 https://www.reddit.com/r/ClaudeAI/comments/1svjlpd/discovery_problem_how_do_you_keep_up_with_skills/oyn5ztj/*
- 2026-09-06 https://news.ycombinator.com/item?id=49593076

**Too long, or unclear what it is (5)**

- 2026-02-25 https://news.ycombinator.com/item?id=47151293
- 2026-03-20 https://news.ycombinator.com/item?id=47463465
- 2026-03-24 https://github.com/garrytan/gstack/issues/421
- 2026-07-26 https://www.reddit.com/r/ClaudeCode/comments/1v6zgsw/organizing_skills/ozuhzw5/
- 2026-08-20 https://github.com/JuliusBrussee/caveman/issues/887

**Updates can change it: version or commit to pin (4)**

- 2025-11-29 https://www.reddit.com/r/ClaudeCode/comments/1p8qz7v/the_frontenddesign_plugin_from_anthropic_is/nrdvwg2/
- 2026-03-15 https://www.reddit.com/r/ClaudeCode/comments/1rurll8/i_built_a_review_and_discovery_site_for_ai_agent/oans69v/*
- 2026-07-20 https://www.reddit.com/r/ClaudeAI/comments/1sly3jm/built_with_claude_project_showcase_megathread/oynnlxy/*
- 2026-12-13 https://github.com/mattpocock/skills/issues/1587

**Skills in general are doubted (4)**

- 2026-05-05 https://news.ycombinator.com/item?id=48018879
- 2026-06-05 https://news.ycombinator.com/item?id=48417097
- 2026-07-31 https://news.ycombinator.com/item?id=49126148
- 2026-12-21 https://news.ycombinator.com/item?id=51000226

**Show an example of the output (4)**

- 2026-06-17 https://www.reddit.com/r/ClaudeCode/comments/1u8aggq/what_proof_would_make_you_trust_a_reusable_claude/os721d2/
- 2026-08-13 https://news.ycombinator.com/item?id=49290941
- 2026-08-20 https://www.reddit.com/r/ClaudeAI/comments/1vqv6pp/how_are_you_guys_discovering_new_claude_skills/p4te4wk/
- 2026-10-11 https://news.ycombinator.com/item?id=50042668

**Judge by popularity or a known author (3)**

- 2026-04-02 https://www.reddit.com/r/ClaudeAI/comments/1sapnyb/these_10_github_repos_completely_changed_how_i/oe04lod/
- 2026-04-06 https://www.reddit.com/r/ClaudeCode/comments/1sdxt9p/skills_agents_build_or_install/oem1pwk/
- 2026-04-09 https://www.reddit.com/r/ClaudeCode/comments/1sgx2oj/build_vs_reuse_claude_skillsagent/of8fwfh/

**README skipped: hand the link to the agent (2)**

- 2026-02-01 https://news.ycombinator.com/item?id=46850612
- 2026-06-01 https://www.reddit.com/r/codex/comments/1ttmed7/using_caveman_skill_with_codex/op4j7kr/

**A polished or AI README is fine (2)**

- 2026-07-30 https://news.ycombinator.com/item?id=49116273
- 2026-09-14 https://news.ycombinator.com/item?id=49703665

**After install, is it even running? (2)**

- 2025-10-18 https://github.com/obra/superpowers/issues/48
- 2026-02-09 https://github.com/obra/superpowers/issues/446

## Not verified

- Reddit wording and dates come from the Pullpush archive only. reddit.com blocked automated reading. Comments edited or deleted later may differ.
- The sample was found by keyword search and picked and coded by one reader. Counts show what was found, not how common a view is among installers.
- Comment authors are not confirmed to be installers. Some are authors or sellers.
- Discord, X replies and GitHub Discussions were not searched. No Dev forum beyond HN and Reddit was counted.
- "No one said a human written polished README lowers trust" holds only for this sample.
- Self-reported claims by project authors (no network calls, install results) were not tested.
- Several HN comments on AI written or long READMEs are about software projects that are not skills.
- The JFrog totals are the vendor's own estimate.