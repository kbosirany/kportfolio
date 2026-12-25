# kportfolio: project context

## Goal

Get Kevin recruited or contacted for his expertise in water and crop
modelling. In one minute, a recruiter or a scientific partner should
understand what he can do, see proof of it, and find how to contact him.

Test of an addition: does it help this visitor trust Kevin or contact him?
Otherwise it stays out. In particular, the site shows a selection of
achievements; the full list of repositories is on the GitHub profile.

Quality attributes, in order (validated on 2026-12-25):
accuracy, clarity, ease of update, accessibility, visual design.

## Decisions in force

- 2026-12-25 (#8): the site is stopped and the repository archived. For
  the goal above, a CV with direct links (GitHub, ORCID, HAL, LinkedIn) does
  better, without a site to maintain. The published site stays online as it
  is; its CV page, never filled, is removed. Reopen if there are demos to
  show, freelance clients to win, or recruiters who ask for more than the CV.
- 2026-12-25 (#4): the public contacts are the GitHub and ORCID profiles
  only. Rejected: showing an email address or a LinkedIn profile.
- 2026-12-25 (#4): the catalogue lists only repositories that a visitor
  can open. CV repositories stay out.
- 2026-12-25 (#2): the site targets recruiters and scientific partners.
  Rejected as main goals: promoting the R packages, a general personal
  page. The packages stay as proof of skill. The current content predates
  this decision and still has to be aligned with it.

## Contracts

- A push to `main` publishes the site.

## Language

The README, code identifiers and code comments are in French, an exception
to the English default. The site is in French, English and Malagasy.

## Check a change

```sh
npm ci
npm run check
npm run build
```

`npm run check` covers categories and duplicates only. It does
not see dead links or empty descriptions: check those by hand.
