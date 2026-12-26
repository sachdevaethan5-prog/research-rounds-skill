# Research Rounds

Ask your coding agent a question and get one answer with sources, after several agents research it and another agent checks their claims.

The skill is five Markdown files, with no scripts. A run starts many agents, searches the web, writes files in your project and commits the answer to git. The run below used at least 1.7 million tokens. Read [SKILL.md](SKILL.md) first.

```bash
npx skills add sachdevaethan5-prog/research-rounds-skill
```

That needs Node 22.20 or later. If it asks, pick your agent. Then type `/research-rounds` and your question in Claude Code, or `$research-rounds` and your question in Codex.

You get a folder of Markdown files. These are from a real run:

- [synthesis.md](examples/skill-launch-page/synthesis.md): the answer, how strong the evidence is, and what nobody could verify
- [5-audit.md](examples/skill-launch-page/5-audit.md): the mistakes and gaps in the research
- [2-published-evidence.md](examples/skill-launch-page/2-published-evidence.md): what one agent found, with links and dates

In that run one agent misread a study, and the audit agent [caught it](examples/skill-launch-page/5-audit.md#file-2-sources):

![Research agent, on popular GitHub repos: "the biggest factors were topic tags", with "topic tags" crossed out. Audit agent, after checking the study: "One source was misread: the study's strongest factor is how popular a repo's topics are, not whether it has topic tags."](.github/correction.png)

## One real run

The question was "What should a new skill's GitHub page contain at launch?" It ran on 2026-12-26 in Claude Code with ten agents on Claude Sonnet 5.6. The page you are reading is laid out the way the answer says.

| Step | What came out |
|---|---|
| Four topic agents | [Popular pages against ignored ones](examples/skill-launch-page/1-popular-vs-ignored.md), [studies](examples/skill-launch-page/2-published-evidence.md), [100 comments](examples/skill-launch-page/3-what-people-say.md) and [a reading test](examples/skill-launch-page/4-live-test.md) |
| Audit | [A misread study, an unsupported claim, a wrong number](examples/skill-launch-page/5-audit.md), and what was still missing |
| Two follow-ups | [Which install commands work](examples/skill-launch-page/6-install-path.md), and [how to show a skill with no pictures](examples/skill-launch-page/7-showing-output.md) |
| Two red teams | The case against [putting proof first](examples/skill-launch-page/8-red-team-proof-first.md) and against [putting install first](examples/skill-launch-page/9-red-team-install-first.md) |
| Second audit | [Fixes to the answer](examples/skill-launch-page/10-second-audit.md), and nothing left that would change it |
| Answer | [Install first, with one line of proof](examples/skill-launch-page/synthesis.md) |

[The agents' reports](examples/skill-launch-page) are all here, mistakes included.

## How it works

1. The agent asks for your limits first, such as budget, deadline and what you have ruled out.
2. It splits the question into topics. Each topic gets one agent and one file.
3. Each agent works in up to five rounds. Every round after the first checks the last one at the original source and looks for evidence against it.
4. An audit agent reads every file and lists contradictions, unverified claims and gaps.
5. New agents fill the gaps, and the audit runs again until nothing left would change the decision.
6. The last two to four options get more research. Then a red team agent argues against each one and judges it fairly.
7. Your main session writes the answer.

The agents are told to put a link and a date on every fact. They are also told not to sign up, pay, post or message anyone unless you approved that exact action.

## When not to use it

For most questions, ask one agent. The question above also went to a single agent, once. It used about 176,000 tokens and 3 minutes, against at least 1.7 million tokens and an estimated 33 minutes ([what that counts](examples/skill-launch-page/cost.md)).

An AI judge that didn't know which was which [preferred the single agent's answer](examples/skill-launch-page/one-agent/verdict.md) and called the difference moderate. It read an earlier draft of the full run's answer, which has been corrected since. The full run did find things the single agent missed, such as that `gh skill install` doesn't work on this repo.

That is one question, tried once each way. Use the skill when a wrong answer would cost you more than the tokens and you will read the files.

- It needs an agent that can start other agents and search the web.
- The full run was only done in Claude Code on Windows. In Codex, the only thing tested is that it finds the skill after installing.
- The audit is an AI model too. Check anything your decision depends on.
- Some sites block automated reading. The skill lists them for you to read yourself.

## Install by hand, update, remove

`npx skills` installs into the current project, or for all your projects with `-g`. It copies the whole repo, the example run included, and sends [anonymous usage data](https://github.com/vercel-labs/skills/blob/main/docs/troubleshooting.md#telemetry). Run these in the same project, or add `-g` here too:

```bash
npx skills update research-rounds
npx skills remove research-rounds
```

Or clone it, then use `git pull` to update and delete the folder to remove it:

```bash
git clone https://github.com/sachdevaethan5-prog/research-rounds-skill "$HOME/.claude/skills/research-rounds"
```

For Codex the folder is `$HOME/.agents/skills/research-rounds`.

## What's in the repo

- [SKILL.md](SKILL.md): the steps, the evidence rules and the known problems
- [assets/](assets): the briefs the agents get, and the shape of the answer
- [examples/](examples/skill-launch-page): the run above
- [AGENTS.md](AGENTS.md): notes for changing the skill

## License

[MIT](LICENSE), Ethan Sachdeva
