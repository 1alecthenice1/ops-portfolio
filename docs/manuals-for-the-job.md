# From a reading to the right page of the manual

| | |
|---|---|
| Period | December 2026, in development |
| Material | Seven public documents, mostly US government manuals (Bureau of Reclamation, US Army, NIST), 58 to 316 pages |
| Result | On 9 questions not used for tuning: 12 of 13 expected facts found, both unanswerable questions turned down, no invented page numbers |

No employer documents are involved. Which documents may be used this way is up to
their owner.

## Problem

A trend says that a transformer runs hotter than its load explains. The next question
is what to check first, and the answer is on page 10 of an 87-page manual. With
five manuals on the shelf, the first job is to know which one to open.

Generic AI summaries don't help here. They don't know the job, they rarely say where
a statement comes from, and they almost never say "this document won't help you".

## What I built

![A question to a transformer manual, the answer with page numbers, and the cited page opened with one tap](../images/manuals.png)

The technician describes the job the way they would to a colleague. The answer always
has the same four parts:

1. **Helps, helps in part, or doesn't help**, with the reason.
2. What the document says for this job, each point with its page.
3. What to do next, starting with whatever keeps people safe and the load up.
4. What the document does **not** cover, and what kind of source would.

Every page number opens that page, so the advice can be checked on the spot. The
tool is instructed never to write a switching sequence. It only says what the
approved procedure has to cover.

It connects to the [rounds trending](rounds-trending.md): a finding such as "GEN-2
fuel level falling 0.41 % a day" becomes a question to all manuals at once. In the
finished app the answer takes about 35 seconds. For that one it pointed to pipe joints,
valve packing, filter drains left open, the gauge itself, and fuel moved between tanks.

## How it finds the page

It works like a person with a manual:

1. Read the contents page and pick the likely sections. AI model, about 4 seconds.
2. Search for the words and the meaning of the question. Small server at home, about
   3 seconds.
3. Read those whole pages, about ten of them, and answer only from them.
4. If something is missing, search once more before answering.

## Results

I wrote down the correct answers from the manuals first, then compared.

| Way of reading, same kind of question | Result | Cost per question |
|---|---|---|
| **Contents, search, whole pages** | 12 of 13 facts on 9 fresh questions | $0.07 |
| First pages only (a common shortcut) | Failed 4 of 4: cover and contents | $0.04 |
| Entire document | As good on 2 of 2 | $0.35 and $0.74 |

With all seven documents searched at once, 13 of 14 questions were answered from
fitting documents, or rightly turned down, at the first try. One manual no longer
contains its generator maintenance schedule. Asked on its own, it was reported as no
help, with the volume the schedule had moved to. Asked together with the others, the
intervals came from another manual.

## What went wrong, and what it taught me

| Mistake | How it showed | Correction |
|---|---|---|
| **My first score was too kind.** It counted a hit when the right *page* was cited. 15 of 16 looked excellent. | I read the answers. One cited page 71 and missed the key sentence on that page: a rising float current can mean thermal runaway. | Scored by key sentence. The same method dropped to 12 of 19, and the real work began. |
| Only half pages were passed on | The missing sentence was in the other half | Always whole pages |
| Technician's words are not the manual's words ("ohmic readings", "internal resistance") | Searches missed entire chapters | Use the contents page, as a person would |
| A long contents page was cut short | "No document covers this", although one had a section on it | More room for the likeliest documents, then checked again |

## Limits

- Nine fresh questions are a small test, and I was the only judge of the answers.
- Text documents in English only: no scans, no drawings, no one-line diagrams.
- It finds and quotes. It does not know the site, and it does not replace the approved
  procedure, the manufacturer or a qualified person.

## Lessons

- Check how a test scores before trusting a good result.
- A tool for technical work must be able to say "this doesn't help".
- Advice about equipment needs its source one tap away.
- Keep the two jobs apart: plain arithmetic finds the problem, AI only helps to read
  about it, and a person decides.
