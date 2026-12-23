# Product Skills

[English](README.en.md) · [实测对照](examples/README.md) · [评测方法](evals/README.md) · [MIT](LICENSE)

四个中文 Skill，帮产品经理整理证据、分析需求、讨论取舍和起草可评审的 PRD。每个都可以单独使用。

**转化降了，下周就该打折吗？** 如果用户既嫌贵又付不了款，先查两群人有多少重叠。支付报错能改变排查顺序，不能证明价格没影响。[看合成题的实测回答](examples/README.md)

## 从手头的问题选一个

| 我手头有什么 | 选哪个 | 拿到什么 |
|---|---|---|
| 几份对不上的周报 | [整理](skills/structuring-information/SKILL.md) | 带出处的摘要，哪些是转述、哪些仍有冲突 |
| 老板指定的解决方案 | [需求分析](skills/analyze-requirements/SKILL.md) | 先查什么，结果不同该怎么做 |
| 一周只能做一件事 | [讨论](skills/discussing/SKILL.md) | 两边的代价和一个能改变选择的问题 |
| 目标和范围已定的产品变更 | [PRD 评审稿](skills/create-prd/SKILL.md) | 逐条可查的行为和反例，冲突的规则留待裁决 |

## 第一次用，试试折扣题

需要能读本地文件的助手，例如已登录的 Codex。请用脱敏材料。首次使用可下载此仓库的 ZIP 并解压，或在空目录中运行下面的命令。

```sh
git clone https://github.com/damon0504/product-skills.git
cd product-skills
```

1. 在本项目根目录里请助手执行下面这句话。也可自行运行下方等效命令，二选一。

   > 请在一个全新的空练习目录里创建 .agents/skills，把本项目的 skills/analyze-requirements 整个文件夹复制进去，核对副本和原件一致，告诉我练习目录的完整路径。同名就停，不覆盖。

```sh
demo=$(mktemp -d) &&
mkdir -p "$demo/.agents/skills" &&
cp -R skills/analyze-requirements "$demo/.agents/skills/" &&
cd "$demo" &&
printf '%s\n' "$PWD"
```

2. 在返回的练习目录新开助手会话，粘贴这句。

> 读取 .agents/skills/analyze-requirements/SKILL.md，按它处理这个问题。我们的付费转化率最近下降了，老板希望下周上线一个会员折扣活动，帮我把需求整理一下。

3. 看助手读的是不是练习副本。答案应提出同口径比较，把折扣留作待验证方案。若只列活动细则或断言某个原因，追问“如果两种现象同时存在，要怎样核对重叠、分别验证？”证据仍不足就先暂停。

## 接着用或安全退出

- **同名或读错文件**。停下，保留原目录。另建空练习目录，重新做第 1 步。把第 2 步的相对路径换成新副本的绝对路径，核对实际读取记录。若读不了，换有权限的空目录。不要合并两个版本。
- **缺少参考页**。核对目录没有多套一层，完整简报要能读到 [brief.md](skills/analyze-requirements/references/brief.md)。重新从整目录复制。更新也用新目录，卸载只移走自己复制的文件夹。
- **换任务**。把两步中的英文目录名一起换成对应链接里的目录名。可先整理，再带着来源、已定范围、冲突和明确更正做分析，剩下要取舍的事交给讨论。[试其他题](examples/README.md)。
- **什么时候停**。不能替你批准、写代码或证实业务效果。只验证本机 Codex 明确读文件的中文任务，未测自动发现、其他宿主或英文效果。终端命令用 macOS 的 sh 测试。

[复测与失败](evals/README.md) · [版本变化](CHANGELOG.md) · [贡献与来源](CONTRIBUTING.md)

## 怎么判断建议有用？

在折扣题的一组回答里，普通回答先写了首购八折，使用需求分析技能后，助手先核对两类信号的重叠人群。[对照原文](examples/README.md)保留了两边的回答。再把题目改成“同一批人既嫌贵又遇到支付失败”，观察助手是否还会把两种原因当成二选一。

四项技能各测五类基础问题，19 次满足全部观察点，另一次同时追问了两项。八道题每题另做三组配对，按同一套规则评判，明确读取技能的回答有 24/24 完整满足，未读取组为 3/24。题目是合成的，提示中明确指定是否读取文件。这个结果只描述这批回答，不能推算日常使用的成功率。

同系列的 Personal Work OS 用于交办和验收跨会话工作，Personal Knowledge Base 用于保留可追溯的判断。编程项目可参考 [SteadyRepo](https://github.com/damon0504/steadyrepo)。使用这些 Skill 无需安装其他项目。
