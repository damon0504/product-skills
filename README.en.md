# Product Skills

[中文](README.md) · Four skills for product decisions in Chinese · [MIT](LICENSE)

**Paid conversion fell. Should you discount next week?** People who mention price may also hit payment errors. Check the overlap before choosing an experiment. [Read the Chinese test excerpts](examples/README.md).

For product managers, teams and independent builders. Start with one task.

| What you have | Choose | What you get |
|---|---|---|
| Conflicting reports | [Organize](skills/structuring-information/SKILL.md) | Sources, duplicates and unresolved differences |
| A proposed feature | [Analyze](skills/analyze-requirements/SKILL.md) | A comparison and next steps for different findings |
| Time for one priority | [Discuss](skills/discussing/SKILL.md) | Trade-offs and one question that can change your choice |
| Agreed behavior to review | [Draft a PRD](skills/create-prd/SKILL.md) | Testable examples and disputed rules held for a decision |

## Try the discount question

Clone this repository into a new folder with `git clone https://github.com/damon0504/product-skills.git`. Open the copy with a local agent that can read files, such as Codex. Use only sanitized inputs.

1. At this repository root, ask your agent to create a fresh empty practice folder, copy the entire skills/analyze-requirements directory under .agents/skills in it, check that the copy matches, and print the practice folder’s full path. Stop on a name collision. Alternatively run this shell command.

```sh
demo=$(mktemp -d) &&
mkdir -p "$demo/.agents/skills" &&
cp -R skills/analyze-requirements "$demo/.agents/skills/" &&
cd "$demo" &&
printf '%s\n' "$PWD"
```

2. Open a new session in the printed folder. Paste this Chinese request.

> 读取 .agents/skills/analyze-requirements/SKILL.md，按它处理这个问题。我们的付费转化率最近下降了，老板希望下周上线一个会员折扣活动，帮我把需求整理一下。

3. Check which file the agent read. Expect a like-for-like comparison before committing to discounts. If you get a campaign plan or a single confident diagnosis, ask how to check overlapping symptoms and test each explanation. Pause if the evidence is too thin.

## Troubleshooting and limits

- On a name collision or wrong file, stop and keep the original. Repeat step 1 in a fresh folder. Give the absolute path of the new SKILL.md and verify the read. Use an accessible empty directory if permissions block you.
- Missing [brief.md](skills/analyze-requirements/references/brief.md) for a full handoff? Check for an extra nested folder. Copy the complete directory to a new location, including for upgrades. To uninstall, move only the copy you made out of the skills folder.
- To switch tasks, change the directory name in both steps. Carry sources, decisions, corrections and unresolved conflicts from notes into analysis. Discuss remaining trade-offs. [Try another example](examples/README.md).
- The skills cannot grant approvals, implement changes or prove business impact. Testing covered explicit Chinese requests in local Codex and the macOS shell. English responses, other hosts and automatic discovery are untested.

[Tests and failures](evals/README.md) · [Changes](CHANGELOG.md) · [Contributing and credits](CONTRIBUTING.md)
