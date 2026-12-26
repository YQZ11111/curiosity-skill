<h1 align="center">Curiosity</h1>
<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.it.md">Italiano</a></p>

## Why Curiosity?

A reader who notices a new word everywhere might ask when it became popular. The question already assumes that the word has become more common. Even a careful account of its history could leave that assumption unexamined.

**Curiosity is an agent skill that brings hidden assumptions into view.** It answers the question, introduces concepts the reader may not know to search for, and shows how to weigh alternative explanations.

## A change in language or a change in attention?

```text
$curiosity-en restraint=40 Why do I keep seeing a word everywhere just after learning it?
```

Psychologists call the impression that something has suddenly become more common the **frequency illusion**. Selective attention can make a newly familiar word stand out on a page. Once a reader suspects the word is gaining ground, confirmation bias can lend extra weight to each new sighting.

The word may also be catching on. One way to check is to compare its occurrences per million words in articles on similar topics from the same publication over time. A rise would support the idea that usage has changed in that publication. The reader’s attention could have changed as well.

## Where else does this approach help?

In an unfamiliar industry, following a single transaction can reveal who sets the terms and who bears the risk. When comparing generations, the agent considers how age, working conditions and historical circumstances might shape the result. It uses evidence from the relevant period and flags gaps in verification. Live research requires web access.

## Control the scope

Set `restraint` in the prompt. It defaults to **20**. Explicit length limits take precedence.

| Setting | Additional context |
| --- | --- |
| 0–29 | Usually 3–5 connections |
| 30–59 | 2–3 complementary perspectives |
| 60–89 | One comparison in depth |
| 90–99 | At most one sentence |
| 100 | Direct answer only |

## Installation

Choose one edition. Run PowerShell from the repository root after setting the destination to your agent's skills directory. Copy the entire folder.

[`$curiosity-zh`](skills/curiosity-zh/SKILL.md) · [`$curiosity-en`](skills/curiosity-en/SKILL.md) · [`$curiosity-it`](skills/curiosity-it/SKILL.md)

```powershell
$lang = 'en'  # zh | en | it
$dest = 'D:/my-project/.agents/skills'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Path "./skills/curiosity-$lang" -Destination $dest
```
