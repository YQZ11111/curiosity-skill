# Curiosity · 求知欲 · Curiosità

**有些问题，得先知道一个词，才知道可以怎么问。**

“刚学会一个词，怎么到处都有人说？” 你可以从这里认识频率错觉、选择性注意和确认偏误，再去看这个词在不同时期的实际使用频率。如果它真的流行起来了呢？

| 版本 · Edition · Versione | 试一试 · Try it · Prova |
| --- | --- |
| [求知欲](skills/curiosity-zh/SKILL.md) | $curiosity-zh 克制值 15，我不懂酒店业务，为什么有房还会拒绝预订？ |
| [Curiosity](skills/curiosity-en/SKILL.md) | $curiosity-en restraint=20 Why do I see a word everywhere once I learn it? |
| [Curiosità](skills/curiosity-it/SKILL.md) | $curiosity-it restraint=30 Perché aspetto tanto se passa un autobus ogni dieci minuti? |

## 中文

先回答，再带你走到原先不知道如何提问的地方。遇到心理现象，讲术语、机制、相近概念和反例。遇到陌生行业，沿一笔交易讲清参与者、利益、规则与风险。比较环境、学科、行业、年龄和人生阶段，用相应时期的数据理解社会现象。

**克制值默认 20，越低展开越多。** 直接在对话中设置，明确的篇幅要求优先。需要实时检索时，所用 Agent 须能联网。无法核验时说明缺口。

## English

Discover what you didn't know to ask. Learn the name of a psychological effect and how to test alternatives. Follow a transaction through an unfamiliar industry. Compare settings, fields, sectors and life stages using evidence from the right period.

**Restraint defaults to 20. Lower values invite more exploration.** Set it in your prompt. Explicit length limits take priority. Live research requires a web-enabled agent. Unverified claims should be flagged.

## Italiano

Scopri ciò che ancora non sapevi chiedere. Impara a riconoscere un fenomeno psicologico e a valutare spiegazioni alternative. Segui una transazione in un settore sconosciuto. Confronta ambienti, discipline, settori ed età con dati del periodo pertinente.

**Il valore predefinito di restraint è 20. Più è basso, più si approfondisce.** Impostalo nel messaggio. I limiti espliciti di lunghezza hanno priorità. La ricerca in tempo reale richiede accesso al web. Le lacune vanno segnalate.

| restraint | 中文 | English | Italiano |
| --- | --- | --- | --- |
| 0–29 | 通常 3–5 条联系 | Usually 3–5 connections | Di solito 3–5 collegamenti |
| 30–59 | 2–3 个互补视角 | 2–3 perspectives | 2–3 prospettive |
| 60–89 | 一个深入对比 | One focused comparison | Un confronto approfondito |
| 90–99 | 最多多讲一句 | One extra sentence at most | Al massimo una frase in più |
| 100 | 只答原问题 | Direct answer only | Solo la risposta |

## 安装 · Install · Installazione

只选一个版本，将整个目录复制到 Agent 的技能目录。下面的 PowerShell 示例从仓库根目录执行，请替换项目路径。

Copy one edition's entire folder into your agent's skills directory. Run this example from the repository root with your own project path.

Copia la cartella completa di una sola versione nella directory delle competenze. Esegui l’esempio dalla radice del repository adattando il percorso.

## PowerShell

~~~powershell
$lang = 'zh'  # zh | en | it
$dest = 'D:/my-project/.agents/skills'
New-Item -ItemType Directory -Force -Path $dest
Copy-Item -Recurse -Path "./skills/curiosity-$lang" -Destination $dest
~~~

## Behavior checks

| Prompt | Expected behavior |
| --- | --- |
| 我刚学的词突然到处都是。 | 解释频率错觉，也说明如何验证词频是否真的上升。 |
| I’m new to hotels. Why overbook? | Explain no-shows, expiring inventory and relocation costs. Compare airlines. |
| Come si lavorava nel 2019? | Specify place and sector. Use data covering 2019 and separate later interpretations. |
| 克制值 100，no-show 是什么意思？ | 预订后未按约到场。 |
