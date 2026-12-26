# What this run cost (2026-12-26)

Token counts and times come from the agent tool's own report for each agent. All ten agents ran on Claude Sonnet 5.6. The main session, which split the topics and wrote the synthesis, is not counted. Neither file 4 nor file 7 says whether the small reader agents they started (33 in all, on Claude Haiku) are included in their count.

| Agent | Tokens | Seconds |
|---|---|---|
| 1 Popular against ignored | 171,290 | 680 |
| 2 Published evidence | 220,875 | 345 |
| 3 What people say | 221,995 | 1,197 |
| 4 Live test | 161,598 | 256 |
| 5 Audit | 189,915 | 306 |
| 6 Install path | 142,734 | 214 |
| 7 Showing output | 213,372 | 219 |
| 8 Red team, proof first | 140,306 | 85 |
| 9 Red team, install first | 129,010 | 73 |
| 10 Second audit | 144,197 | 165 |
| **Total** | **1,735,292** | |

Agents in the same wave ran side by side, so the slowest one sets the time: 1,197 + 306 + 219 + 85 + 165 seconds, about 33 minutes. A usage limit stopped agents 6 and 7 partway, and their time before that is not in the table.

For comparison, one agent asked the same question once used 176,352 tokens and 173 seconds.
