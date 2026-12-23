# The Institute of Microbiome Literacy (TIML)

Free microbiome literacy for the general public — the "Khan Academy of
microbiome literacy." TIML teaches how the communities of microbes that live
in and on the human body work, in plain language, at no cost to learners.
Only an optional verified certificate may ever carry a fee; the education
itself is free.

## What this repository is

The complete static website of the Institute's academy:

- `index.html` — the entire academy in one self-contained page: home,
  curriculum (5 levels × 12 modules), module lessons with readings,
  exercises and 10-question pass gates, characters, games, pathways,
  glossary, community, FAQ and legal pages.
- `assets/` — images and the module films.
- `assets/video/` — the twelve Level One opening films (Modules 1–12),
  one per module, encoded for web streaming (faststart, keyframes every
  2 seconds, ~385 kbps learner encodes). Narration is in English, with
  French, Arabic, Nigerian Pidgin and Swahili subtitle tracks in
  `assets/subtitles/`.
- `assets/lang/` — French, Arabic, Nigerian Pidgin and Swahili
  translations of the interface and all of Level One (Arabic renders
  right-to-left); English is the default.
- `icon.webp` — site icon.
- `space.json` — origin metadata from the authoring workspace.

## Structure of the learning program

- **Level One (Modules 1–12)** is built to the full standard: each module
  has an opening film of about five minutes, a magazine-style reading,
  exercises, checked references, and a ten-question Module Test
  ("Test Yourself", the distinct final step before Continue).
- Levels Two to Five are in active development and open to learners as
  they are completed.

## Scientific integrity

Every module's references are verified against PubMed/Crossref before
publication. Content is literacy, not treatment: no cure claims, no
causation from correlation, and evidence is graded honestly
(established / emerging / uncertain). Technical terms are defined in
plain words for a general audience.

## Deployment

The site is a static build with no server or database. It is deployed to
Cloudflare Workers (static assets) on the Institute's Cloudflare account
and served at:

https://timl.abbapropservices.workers.dev

This repository is the source of record for the code; the live site is
updated by re-deploying this source to Cloudflare.

## Note

This site was built with AI assistance. AI can make mistakes — content is
checked against primary sources, and readers should verify important
information and do their own research.
