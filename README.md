<h1 align="center">Curiosity · 求知欲</h1>
<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.it.md">Italiano</a></p>

## 为什么要有 Curiosity

人可以查证一个陌生的概念，却很难主动检索一个尚未意识到其存在的概念。常规问答往往沿着提问者已有的思路展开。即使每次回答都准确，连续追问也可能始终局限在同一种解释之内。

**Curiosity 是一项帮助提问者发现认知盲区的 Agent Skill。** 它先回答原问题，再引入相关概念、解释机制与反例，使提问者能够发现原先未曾考虑的可能性。

> **为什么刚学会一个词，便觉得它随处可见？**

这种体验可能源于心理学中的**频率错觉**。选择性注意使原本容易忽略的词变得醒目，确认偏误则可能使人更看重那些印证“这个词越来越常见”的例子。

还有一种可能：这个词确实正在流行。比较同一来源、相近题材的文本中，该词在不同时期每百万词的出现次数，可以检验这一解释。词频上升与注意力变化也可能同时发生。

## 探索方向

- **心理与社会现象**　解释专业术语及其形成机制，辨析相近概念，说明哪些观察会削弱原有解释。
- **陌生行业与业务**　沿一笔交易梳理参与者、利益分配、规则与风险，再对照其他行业的同类流程。
- **群体差异与时代背景**　比较不同地区、行业、年龄与人生阶段的经验。讨论现状时优先采用最新可核验数据，回顾历史时以对应时期的资料为准。

实时检索需要 Agent 具备联网能力。资料不足时，回答应明确指出尚无法核实的部分。

## 调用与克制值

```text
$curiosity-zh restraint=40 为什么刚学会一个词，便觉得它随处可见？
```

在提问中设置 `restraint`，默认值为 **20**。数值越高，主动拓展越少。明确的篇幅要求优先。

| 克制值 | 拓展范围 |
| --- | --- |
| 0–29 | 通常展开 3–5 条相关线索 |
| 30–59 | 选取 2–3 个互补视角 |
| 60–89 | 深入比较一组差异 |
| 90–99 | 最多补充一句 |
| 100 | 仅回答原问题 |

## 安装

选择一个语言版本，将完整目录复制到 Agent 的技能目录。以下 PowerShell 示例从仓库根目录执行，请按实际环境修改目标路径。

[`$curiosity-zh`](skills/curiosity-zh/SKILL.md) · [`$curiosity-en`](skills/curiosity-en/SKILL.md) · [`$curiosity-it`](skills/curiosity-it/SKILL.md)

```powershell
$lang = 'zh'  # zh | en | it
$dest = 'D:/my-project/.agents/skills'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Path "./skills/curiosity-$lang" -Destination $dest
```
