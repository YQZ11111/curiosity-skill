# Curiosity · 求知欲 · Curiosità

> “My line is always the slowest.”  
> With four equally matched lines and no ties, someone beats you three times out of four on average. You finish last only once in four. Which event have you been counting?

| Language | Skill | Try it |
| --- | --- | --- |
| 中文 | [求知欲](skills/curiosity-zh/SKILL.md) | $curiosity-zh 为什么多开几个窗口，排队反而更久了？ |
| English | [Curiosity](skills/curiosity-en/SKILL.md) | $curiosity-en Why can opening more counters make a wait longer? |
| Italiano | [Curiosità](skills/curiosity-it/SKILL.md) | $curiosity-it Perché a volte si aspetta di più quando aprono altri sportelli? |

## 中文

从随口一句话里发现值得探索的问题。先回应原意，再追究机制、寻找反例，或借其他学科的视角，给出一个能检验的想法。只要答案时就停下。

选择一个版本，将对应的整个目录复制到支持 SKILL.md 的 Agent 的技能目录。以项目级安装为例，在仓库根目录运行下面命令，将目标路径改成自己的项目路径。无需运行脚本或配置密钥。

## English

Turn an offhand remark into a testable idea. Answer first, then follow a mechanism, counterexample or connection to another discipline. Stop when the user wants only the result.

Choose one edition. Copy its entire folder into your agent’s skills directory. For a project that discovers skills under .agents/skills, run the example below from this repository, replacing the destination. No scripts or keys required.

## Italiano

Da un’osservazione casuale a un’idea da verificare. Prima rispondi, poi esplora un meccanismo, un controesempio o un legame con un’altra disciplina. Fermati se la persona chiede solo il risultato.

Scegli una versione e copia la cartella completa nella directory delle competenze del tuo agente. Per un progetto che usa .agents/skills, esegui l’esempio dalla radice di questo repository e sostituisci la destinazione. Non servono script né chiavi.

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
| 我观察到每次带伞都不下雨。 | 考虑没带伞的日子，建议同时记录带伞与降雨情况，避免直接断言原因。 |
| If my service gets faster, will the queue disappear? | Compare arrivals with capacity and test a burst of arrivals. |
| Traduci solo “queue” in italiano nel contesto di un supermercato. | fila |
