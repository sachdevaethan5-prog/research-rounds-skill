# Published evidence: what a new skill's GitHub page should contain at launch

All pages read on 2026-12-26. Dates after a source are its publication date.

## Headline

1. No study found shows that changing a README causes more stars. The README findings are comparisons of popular and unpopular code repositories, and none covers Agent Skills pages or a repository starting at 0 stars.
2. The best causal study of attention: a burst of tweets adds about 7% to a repository's new stars, and bursts from the project's own contributors attracted 38% fewer new stars than bursts from others.
3. On a 390 by 844 phone screen, GitHub shows the About box and file list and no README text at all. The description is the one line of yours a phone visitor is sure to see.
4. Star counts can be bought, and popular pages also differ in age, topic, license and promotion. Copying a popular page is weak evidence.

## Round 1: broad survey

Searched for studies of README content, promotion, owner effects, fake stars, dwell time and scrolling, and for GitHub and X documents. Main leads: four README studies, one causal tweet study, one large fake star study, two dwell and scroll studies. No study was found of README content for Agent Skills.

## Round 2: the claims checked in the papers themselves

### README content and popularity (all correlation)

**A. Liu, Noei, Lyons, "How ReadMe files are structured in open source Java projects", Information and Software Technology 148, 2022.** [PDF](http://individual.utoronto.ca/klyons/files/2022-ReadMe.pdf)
- 14,901 Java repositories; section tests on the 11,594 English ones. Measure: stars.
- Effect sizes by section (the paper labels them Cohen's d): license 0.416, contributing 0.415, usage 0.314, installation 0.311, credits 0.287, table of contents 0.219, description 0.039. That is small to medium at best.
- Median stars with a contributing section 9, without 2.
- The most common README structures belong to the less popular repositories.
- A timing test on 182 repositories found star increases following section changes in 58.2% and preceding them in 29.1%. That is order in time, not proof of cause.
- **It removed repositories with zero stars and with only one committer**, so it says nothing direct about a solo launch.

**B. Wang, Wang, Chen, "Study the Correlation Between the readme File of GitHub Projects and Their Popularity", preprint dated 2023-08-15.** [PDF](https://petertsehsun.github.io/papers/jss_2023_readme.pdf)
- 5,000 sampled, 1,566 left after filters: 756 with over 100 stars, 810 with 0 stars. Repositories under one year old were removed.
- Differences (Cliff's delta): links 0.67 (large), length 0.63 (large), images 0.41 (medium), lists 0.39 (medium), code blocks 0.26 (small), badges 0.26 (small).
- In the model with controls, the biggest factors were topic tags (0.49) and license (0.22), then lists (0.16), number of README updates (0.089), update interval (0.086), length (0.047), links (0.038). **Images (0.01, p 0.22), code blocks (0.01, p 0.62) and heading words (p 0.54) were not significant.**
- The authors write that their aim is not to uncover causal relationships. Popular projects may get updated more because they are popular.

**C. Venigalla and Chimalakonda, "An Empirical Study On Correlation between Readme Content and Project Popularity", preprint, 2022-06-21.** [arXiv](https://arxiv.org/html/2206.10772v1)
- About 2,000 repositories, 1,950 READMEs, 10 languages. "Popular" was a rank built from stars, forks, watchers and pull requests; the star cut was about 5,000 against under 100.
- Images, links and lists went with popularity (lists not in every language). Animated images, video and tables did not. Sections on contribution and references ranked highest.
- Correlation only. No numeric effect sizes in the text.

### Owner, age and followers (all correlation)

- Borges and Valente, "What's in a GitHub Star?", top 5,000 repositories. [arXiv](https://arxiv.org/pdf/1811.07643), 2018. Median stars 3,067 for organization owners and 2,723 for users: a very small effect (d = -0.178).
- The same paper found that owners of repositories with viral growth had the youngest accounts and a median of 0 followers. This is evidence against "you need a following", but only among repositories that already reached the top 5,000.
- Borges, Hora, Valente, ICSME 2016, top 2,500: user owned median 3,298, organization 3,622; age barely related to stars (rho 0.076). [arXiv](https://arxiv.org/html/1606.04984)
- (U) Blincoe and others, Information and Software Technology 70, 2016: popular users steer their followers to new projects (800 survey answers, 199 much followed users). Seen only in a search summary of this [listing](https://aminer.org/pub/5736961e6e3b12023e52f778/understanding-the-popular-users-following-affiliation-influence-and-leadership-on-github).

### Promotion

**Fang, Lamba, Herbsleb, Vasilescu, "This Is Damn Slick!", ICSE 2022.** [PDF](https://cmustrudel.github.io/papers/fang2022twitter.pdf). The strongest design found: difference in differences with matched control repositories on 44,544 tweets about 2,370 repositories. Stronger than correlation, weaker than an experiment.
- A tweet burst adds about 7% to new stars. The typical treated repository gained a median of 9 stars in the comparison window before, so this is about one extra star per burst on average.
- More original tweets meant a bigger effect (doubling them: about 11% more).
- Bursts from the project's contributors attracted 38% fewer new stars than others, holding tweet count fixed.
- Hashtags went with fewer new stars.
- These were established repositories, not new ones at 0.

**Borges and Valente, "How do Developers Promote Open Source Projects?"** [arXiv](https://arxiv.org/pdf/1908.04219), 2019. Among popular projects, successful Hacker News posts (the top 10% by upvotes) went with a median of 138 stars in the three days after, against 74 in the three days before. Correlation; release timing could explain part.

**Kraishan, "Launch-Day Diffusion", preprint, 2025-11-06.** [arXiv](https://arxiv.org/pdf/2511.04453). 138 AI tool repositories posted on Hacker News. Mean gain 121 stars in 24 hours, 289 in a week; medians "much lower" and not given. Post score, existing stars and posting hour predicted best. README length was only a secondary predictor, with no effect size given. Observational and small.

Meakpaiboonwattana and others, preprint, 2025: on 163 AI projects stars rose in the month after a Hacker News post (p = 0.001), size not reported, no control group. [arXiv](https://arxiv.org/html/2506.12643v1)

**Which drives stars more?** No study found puts content, promotion, following and owner type in one causal model. What can be said: owner type is very small; outside attention has a measured effect; README features are associations only.

### Fake stars

He and others, "Six Million (Suspected) Fake Stars on GitHub", ICSE 2026. [arXiv](https://arxiv.org/html/2412.13459v2), version of 2025-09-06.
- About 6 million suspected fake stars from 2019 to 2024 (3.81 million after their filtering, in 18,617 repositories).
- At the July 2024 peak, 16.66% of repositories with 50 or more stars that month had a fake star campaign.
- Most go to short lived phishing and malware repositories. Among the rest, AI/LLM is a leading category.
- In their panel model a fake star attracts some real stars for two months, a fraction of what a real star does, then the cumulative effect turns negative. Not causal proof.
- Their advice: "We suggest that star counts should not be used for high-stakes decisions by themselves." ([source](https://arxiv.org/pdf/2412.13459))

What this does to lessons from popular repositories: stars measure attention, partly bought, shaped by promotion and owner. A trait shared by popular pages may be a result of popularity or of something else. Skill repositories are in a category where fake stars occur.

Stars still matter to readers: 73% of 777 surveyed developers said they consider the star count before using or contributing to a project ([Borges and Valente](https://arxiv.org/pdf/1811.07643); survey, 2018).

### How long a visitor stays and how far they read

- Liu, White, Dumais, SIGIR 2010. [PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2010/10/dwelltime.pdf). 205,873 pages with 10,000 or more visits each. On 98.5% of pages the chance of leaving is highest at the start and falls the longer one stays. The authors call it "screen-and-glean". Data from a browser toolbar, about 2010, general web.
- Nielsen's reading of that study: many leave in 10 to 20 seconds, and the average visit is under a minute. [NN/g, 2011-09-11](https://www.nngroup.com/articles/how-long-do-users-stay-on-web-pages/).
- Fessenden, eyetracking, 120 people, over 130,000 fixations, 1920 by 1080 desktop: about 57% of viewing time above the fold, 74% in the first two screenfuls. [NN/g, 2018-04-15](https://www.nngroup.com/articles/scrolling-and-attention/). NN/g sells usability consulting and training.
- Neither studied GitHub or phones. No eyetracking study of READMEs was found.

## Round 3: platform documents, a direct look, and evidence against

### GitHub's own documents

- With no social preview image, "Until you add an image, repository links expand to show basic information about the repository and the owner's avatar." Custom image: PNG, JPG or GIF under 1 MB, at least 640 by 320, best 1280 by 640. [Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview)
- The README is often the first thing a visitor sees; it usually says what the project does, why it is useful, how to start, where to get help and who maintains it. GitHub builds an outline from headings. [Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- Topics help people find repositories, show on the main page, up to 20, each 50 characters or fewer. [Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics). No document found says how much traffic topics bring.

### Direct observation (first hand, signed out, 2026-12-26)

Pages viewed: [anthropics/skills](https://github.com/anthropics/skills) and a small 0 star skill repository, [lvsiba-pixel/norma-design-code](https://github.com/lvsiba-pixel/norma-design-code), in a headless Edge at two widths. Two pages only.

- **Phone width (390 by 844):** header, then About (description, topics, stars, forks), then the file list. On neither page does any README text appear on the first screen.
- **Desktop (1440 by 900):** file list first, README below it, About on the right. With 5 entries in the list, the README title, one paragraph, one heading and an install command fit. With 7 entries and a note and badge on top, only the note, badge and title fit.
- **Link tags GitHub sends:** `twitter:card` is `summary_large_image`, the title is "GitHub - owner/repo: description", the image is 1200 by 600.
- **GitHub's default card image** shows owner/repo in large type, the description, the avatar, and counts. For the 0 star repository it prints "0 Stars" and "0 Forks" ([page whose card this is](https://github.com/lvsiba-pixel/norma-design-code)). A custom image replaces this.

### X

- No current first party document for link cards was found. The current docs index at [docs.x.com](https://docs.x.com/llms.txt) lists no card page, and the old developer.x.com page refused automated reading (HTTP 402).
- An [archived copy from 2025-01-15](https://web.archive.org/web/20250115115909/https://developer.x.com/en/docs/x-for-websites/cards/overview/summary-card-with-large-image) says: "Images for this Card support an aspect ratio of 2:1 with minimum dimensions of 300x157 or maximum of 4096x4096 pixels. Images must be less than 5MB in size." It lists title, description and image tags. It may describe an older layout than the one X shows today.
- (U) Since 2023-10-05 X has shown link cards as an image with a small domain label and no headline below ([TechCrunch](https://techcrunch.com/2023/10/05/x-cuts-headlines-from-link-previews-as-musk-wants-users-posting-directly-on-the-platform)). In January 2024 a small headline came back over the image ([9to5Google](https://9to5google.com/2024/01/04/twitter-x-headlines-link-preview/), seen only in search results).
- **No first party source confirms what a link card shows on X today**, whether the description appears, or how large the image is on a phone. Plan as if only the image and a short title are seen.

### Evidence against the leading lessons

- Images help? Associated in B and C, not significant in B once topics, license and the rest are controlled. Liu (A) lists image links as associated. Net: weak.
- Longer README helps? Large raw difference in B, small importance with controls. Reverse cause is likely.
- A following is required? Viral owners in the top 5,000 had a median of 0 followers. But survivors only.
- Tweeting your own link works? Measured tweets help on average, insiders' tweets less than others'.
- Follow GitHub's recommended sections? Associated in A, but the most common structures were among the less popular.

## Round 4: last checks

Read the dwell time paper itself (205,873 and 98.5% confirmed), the fake star paper's own text, and the archived X page. Searched once more for a causal study of README changes and for one controlling for both README and followers: none found. Nothing changed the conclusions. Stopped here. No page read in this research carried instructions aimed at AI models. Web search worked throughout.

## Lessons for the page, with evidence strength

"Strong" would need a causal result that fits this case. Nothing here reaches it.

| # | Lesson | Strength | Source |
|---|---|---|---|
| 1 | Write the About description as a full plain sentence of what the skill does. It shows above everything on a phone, in the link title and on the default card | Moderate that it is seen (direct observation); none that it raises stars | Round 3 observation |
| 2 | Upload a social preview image (1280 by 640, under 1 MB, solid background) that states what the skill does in large text. It also replaces a card that reads "0 Stars" | Moderate on what GitHub sends; weak on what X displays; none on effect on stars | GitHub docs, direct observation |
| 3 | Put what it does and how to install it at the very top of the README | Weak for stars; the leaving pattern behind it is moderate for web pages in general | Liu, White, Dumais; NN/g; studies A, C |
| 4 | Keep root files few so the README starts higher on desktop | Weak (two pages observed, arithmetic more than research) | Round 3 observation |
| 5 | Include install, usage and license sections | Weak (correlation, small to medium, code repositories) | Study A; license also B |
| 6 | Add a license file | Weak (correlation, one of the larger factors in B) | Studies A, B |
| 7 | Add topic tags | Weak (correlation; B's largest factor may reflect subject, not tagging) | Study B, GitHub docs |
| 8 | Use lists and useful links, not one block of prose | Weak (correlation in B and C) | Studies B, C |
| 9 | For a skill with no visual output, do not force a picture or GIF into the README. Animated images and video showed no link with popularity, and images dropped out under controls | Weak | Studies B, C |
| 10 | Show a real example of input and output as text or code | None found either way for this; code blocks alone were small and not significant under controls | Study B |
| 11 | Badges, table of contents, credits, contributing section at launch: can wait | Weak either way; contributing is associated with stars in A, likely because popular projects get contributors | Studies A, B |
| 12 | Who posts and reposts matters; try to get honest mentions from people other than yourself | Moderate (one quasi experimental study, established repositories) | Fang 2022 |
| 13 | Skip hashtags in the post | Weak (one study, side finding) | Fang 2022 |
| 14 | Keep updating after launch | Weak for stars (update count associated, cause may run backwards) | Study B |
| 15 | Do not copy a popular repository's page as if it caused the stars | Moderate to support caution | He 2026, studies A, B |
| 16 | How much the page itself can move the outcome | None: no study separates it | All of the above |

For the question "page or poster": the published evidence gives outside attention a measured effect and gives page content only associations. That does not prove the page matters less. It means nobody has measured it.

## Not verified

- Any causal effect of README content, preview image, description or topics on stars.
- Any study of Agent Skills pages, of repositories starting at 0 stars, or of skills with text only output.
- What X shows on a link card today, on web and apps, and whether X ranks posts with links lower. No first party source read.
- The effect of a custom preview image on clicks from X.
- How many visitors from X arrive on a phone, and how X's in app browser renders GitHub. The phone view here was a narrow desktop browser, not a real phone.
- Blincoe 2016 findings (U). The TechCrunch and 9to5Google accounts of X cards (U).
- Study B's journal publication: the copy read is a preprint.
- Whether Fang's insider penalty holds for a first post from an account with few followers.
