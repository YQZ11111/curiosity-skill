<h1 align="center">Curiosità</h1>
<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.it.md">Italiano</a></p>

## Perché Curiosità

Una parola appena appresa sembra comparire ovunque. Per ricostruirne la diffusione si può consultare un archivio di giornali. È meno immediato chiedersi quante volte quella stessa parola sia passata inosservata durante la lettura.

**Curiosità è una skill che aiuta l’agente a far emergere gli aspetti di un problema che la domanda lascia impliciti.** Alla risposta iniziale affianca i concetti utili per approfondire il fenomeno e indica come mettere alla prova le diverse spiegazioni.

## L’illusione di frequenza

```text
$curiosity-it restraint=40 Perché una parola di cui ho appena imparato il significato sembra comparire ovunque?
```

Conoscere il significato di una parola può cambiare il modo in cui si legge. Per effetto dell’**attenzione selettiva**, il termine ora risalta fra gli altri. Se si è già convinti che sia di moda, il *bias di conferma* può indurre a dare particolare peso a ogni nuova occorrenza.

L’espressione *illusione di frequenza* descrive questa impressione. Resta da stabilire se l’uso della parola sia davvero aumentato. Si possono confrontare, in periodi diversi, articoli della stessa testata su argomenti simili e contare le occorrenze per milione di parole. Una maggiore diffusione del termine può accompagnarsi a una maggiore attenzione da parte di chi legge.

## Altri ambiti di applicazione

Per comprendere un settore poco noto, l’agente segue una singola transazione e ricostruisce gli interessi delle parti, le regole e la ripartizione dei rischi. Nei confronti fra generazioni considera anche l’età e le condizioni sociali dell’epoca. Segnala le lacune nelle fonti e, se dispone di accesso al web, può verificare le informazioni più recenti.

## Ampiezza della risposta

Il parametro `restraint` si indica nella richiesta e ha un valore predefinito di **20**. I limiti di lunghezza espliciti hanno la precedenza.

| Valore | Approfondimento |
| --- | --- |
| 0–29 | In genere 3–5 collegamenti |
| 30–59 | 2–3 prospettive complementari |
| 60–89 | Un confronto approfondito |
| 90–99 | Al massimo una frase in più |
| 100 | Solo la risposta al quesito |

## Installazione

È sufficiente una sola versione. Dalla radice del repository, eseguire i comandi PowerShell dopo aver adattato il percorso di destinazione. La copia comprende l’intera cartella.

[`$curiosity-zh`](skills/curiosity-zh/SKILL.md) · [`$curiosity-en`](skills/curiosity-en/SKILL.md) · [`$curiosity-it`](skills/curiosity-it/SKILL.md)

```powershell
$lang = 'it'  # zh | en | it
$dest = 'D:/my-project/.agents/skills'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Path "./skills/curiosity-$lang" -Destination $dest
```
