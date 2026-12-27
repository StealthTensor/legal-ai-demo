# legal-ai

Legal research and drafting for Indian advocates. Describe a case in plain words. It works out
which papers the case needs, asks for the facts it is missing, and drafts each one with every
citation checked against its source.

Tested by a lawyer.

![legal-ai opens with what stands in the way of filing, then asks two questions before it drafts](./assets/questions.webp)

<sub>Demo data. The names and the case are made up.</sub>

## The idea

Language models invent case law, and a made-up citation in court is worse than none. So the
model never gets the last word here. It writes, then ordinary code compares every quote,
citation, section, date and sum with the source and with what you said. If something doesn't
match, the export is blocked until a person settles it.

![A draft writ petition open beside the chat, with a check mark or a warning on each citation](./assets/draft.webp)

## How a paper is made

```mermaid
flowchart LR
  facts["Facts<br/>and uploads"] --> research["Research<br/>judgments, Acts, web"]
  research --> ask{"Anything<br/>missing?"}
  ask -- "yes" --> you["Asks you"]
  you --> draft["Draft"]
  ask -- "no" --> draft
  draft --> check{"Checks<br/>in code"}
  check -- "no match" --> blocked["Export blocked"]
  check -- "all match" --> word["Word file in<br/>the court's format"]
```

1. **The verdict comes first.** An answer opens with what stands in the way of filing.
2. **Questions come before papers.** Facts a paper will swear to are asked for once, up front.
3. **Gaps stay visible.** What nobody told it is marked `[confirm: ...]`. A law it could not
   open is named, never assumed.

## What it reads

| Source | Coverage |
|---|---|
| Supreme Court | 38,415 judgments |
| Telangana and Andhra Pradesh High Courts | 14,951 orders, mostly labour matters |
| Acts | any Act on India Code, fetched by title |
| Web | public pages and PDFs, read during research |

## Built with

Python and Postgres (ParadeDB for search) for the engine, Next.js for the app, about 3,600
tests. The servers run on the advocate's own machine. The model provider sees what a prompt
contains, and web research works from a case file with the client's details masked.

## About this repo

This is the showcase. The source is private. legal-ai is a drafting assistant, not a lawyer:
read every paper and confirm every authority before you file.
