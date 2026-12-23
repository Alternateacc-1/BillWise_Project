# BillWise

**A bill checker that has to pass its own check.**

Take a photo of an Indian medical bill. BillWise finds the medicines priced above the government's limit and writes a polite letter asking why.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.svg">
  <img src="docs/images/hero-light.svg" width="880" alt="Two readers scan five lines of a sample bill. Paracetamol is within the limit. Augmentin is 280.22 rupees over. A metal stent is 12,446.39 rupees over. Room rent has no government limit. On the last line the readers disagree, so BillWise does not guess.">
</picture>

*Five lines from a sample bill we made up. The limits and the results are real.*

## Why two readers?

Because one can't doubt itself. During the hackathon our second reader stopped working. The app kept running, became more certain, and flagged a line that was fine.

BillWise compares two readings of each bill. When they disagree, it says so instead of guessing. AI only does the reading; fixed rules decide every price.

![The report screen of the app, with three flagged lines and the evidence for one of them](docs/images/report.png)

## Then we checked ourselves

We gave our own claims the same treatment.

| Our claim | Verdict | Why |
|---|---|---|
| Rules decide, not AI | 🟢 Holds up | [All the maths is plain Python](backend/app/pipeline/audit.py) |
| It gets our six test bills right | 🟢 Holds up | [46 of 46 checks, no false flags](eval/run_eval.py) |
| Every limit has a source | 🟢 Holds up | [Order number and date, in the report and the letter](backend/app/pipeline/letter.py) |
| Disputed lines aren't priced | 🟡 Mostly | [Misses rows it can't match up](docs/limitations.md#10-a-fair-price-can-still-be-flagged) |
| It notices a broken reader | 🟡 Partly | [The report says so, but nobody is alerted](backend/app/pipeline/readers_aws.py) |
| It uses the right tax | 🟡 Not yet | [Always 12% GST; most medicines are now 5%](backend/app/config.py) |
| It never flags a fair price | 🔴 Wrong | [A box billed as "quantity 1" can fool it](docs/limitations.md#10-a-fair-price-can-still-be-flagged) |
| It reads real photos well | ⚪ Can't say | [We never measured it](docs/limitations.md#6-brand-resolution-has-a-long-tail) |

## Made by

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ticket-dark.svg">
  <img src="docs/images/ticket-light.svg" width="640" alt="Team VersionOne: Tejas Mogare, Viren Sawant, Satvik Shinde and Shreyas Pakhale. First Commit hackathon by WeMakeDevs and AWS, 17 to 20 September 2026. Judges' score: 26 out of 30.">
</picture>

Built in four days. [Certificate](https://www.wemakedevs.org/certificates/7N3C7VH48H)

## Try it

[Run it on your computer](docs/self-hosting.md), free and offline · [How it works](docs/architecture.md) · [Why it works this way](docs/decisions.md) · [What it can't do](docs/limitations.md)

<sub>Not legal or medical advice, and not connected to the government. Price limits: [NPPA](data/README.md), downloaded 18 September 2026. Brand names: [Indian Medicine Dataset](https://github.com/junioralive/Indian-Medicine-Dataset) (MIT). The code has no licence, so please ask before reusing it.</sub>
