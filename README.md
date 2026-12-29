# legal-ai

**A research and drafting assistant for Indian advocates. Describe a case in plain words: it works out which papers the case needs, asks for the facts it is missing, and drafts each paper. Then ordinary code checks the draft against its sources.**

It works, and a lawyer has tested it. The source is private; this page shows what it does.

![legal-ai opens with what stands in the way of filing, then asks two questions before it drafts](./assets/questions.webp)

<sub>The real app with demo data. The person and the case are made up.</sub>

## The idea

Language models invent case law, and a made-up citation in court is worse than none. So the
model never gets the last word here. It writes, then code compares every quote, citation,
section, date and sum with the source and with what you said.

A finding either blocks or warns. While one block is open, the app gives you no Word file:
correct the draft, or confirm the fact.

| Blocks the export | Only a warning, for you to check |
|---|---|
| A quote that isn't word for word in the paragraph it cites. Nearly the same is not enough. | A quote from a scanned judgment that matches once scanning dirt is ignored |
| A citation or case number that can't be found | A judgment that is in the collection but wasn't read for this case |
| A section that doesn't exist, or the old law where the new one applies | A section that today's official text no longer has, or that couldn't be compared with it |
| A name, phone number, age or address that you never gave it | A holding credited to the wrong court |
| A date or sum that is neither yours nor in a cited source | A sum that seems to come from the law and not from your case, or a total it added up itself |
| Anything still marked `[confirm: ...]` | A doubt from the second reading that code could not correct |

Without a block it still asks you to confirm that you have read the draft.

![A draft writ petition open beside the chat, with a check mark or a warning on each citation](./assets/draft.webp)

<sub>The green mark is a citation that passed. The yellow one has a warning.</sub>

## How a paper is made

```mermaid
flowchart LR
  facts["Facts<br/>and uploads"] --> research["Research<br/>judgments, Acts, web"]
  research --> ask{"Anything<br/>missing?"}
  ask -- "yes" --> you["Asks you"]
  you --> draft["Draft"]
  ask -- "no" --> draft
  draft --> check{"Checks<br/>in code"}
  check -- "a block" --> blocked["No Word file<br/>until it is settled"]
  check -- "no block" --> word["Word file in<br/>the court's format,<br/>warnings beside it"]
```

1. **The verdict comes first.** An answer opens with what stands in the way of filing.
2. **Questions come before papers.** Facts a paper will swear to are asked for once, up front.
3. **Gaps stay visible.** What nobody told it is marked `[confirm: ...]`. A law it could not
   open is named, never assumed.

## What it reads

| Source | Coverage |
|---|---|
| Supreme Court | 38,415 judgments, 1950 to November 2026 |
| Telangana and Andhra Pradesh High Courts | 14,951 orders, mostly labour matters |
| Acts | any Act on India Code, fetched by title |
| Web | public pages and PDFs, read during research |

## What went wrong first

I ran the first real question through the checker and it blocked the answer 14 times. Almost
every block was the checker's own fault: a comma inside a closing quote, a scan with dirt in
the margin, a quote paired with the wrong source. I taught it to ignore typography and dirt,
but never a changed word. The same answer now has one block, and that one is right: the model
had quietly corrected a typo in the judgment.

## Limits

- The checks show that a quote is in its source. They don't show that the argument is right.
- It knows two High Courts, not all of them. Rules and repealed Acts have to be found on the web.
- The model provider sees what a prompt contains. Web research works from a case file with the
  client's details masked, but masking goes by patterns and can miss something, and the other
  side's name does go out.
- One lawyer has tested it. It is not a product with customers.

## Built with

Python and Postgres (ParadeDB for search) for the engine, Next.js for the app, about 3,600
tests. The servers run on the advocate's own machine.

legal-ai is a drafting assistant, not a lawyer: read every paper and confirm every authority
before you file.
