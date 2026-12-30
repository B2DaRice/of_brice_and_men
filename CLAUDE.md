# CLAUDE.md

Rules for every agent (and person) working in this repository. Read this file first, then the
[root README](README.md), then the README chain for the folder you are about to work in.

## What this project is

A developer portfolio for Brice Garlick. The code is part of the portfolio, so it has to be as
readable as the site itself. The [Master Plan](MASTER_PLAN.md) holds the full requirements, the
phases and the questions that are still open.

## Rules

### 1. Branches and pull requests

- Always work from a feature branch. Never commit to the master branch.
- Commit and push feature branches to `origin` as needed.
- Every change reaches the master branch through a pull request. Brice is the only person who
  approves those pull requests. Never approve or merge one yourself, and never turn on auto-merge.
- When a piece of work builds on a branch that has not been merged yet, cut the new branch from that
  branch and open the pull request against it, so the diff shows only the new work.

> In this repository the master branch is named `main`. Wherever a rule says "master", it means `main`.

### 2. Comments in code

- Every function, method, class, component, hook and exported type written by hand has a description
  comment that a person can understand without reading the body.
- Use the format native to the language: XML documentation comments in C#, TSDoc in TypeScript.
- Say what it is for and anything surprising about it. Do not restate the code line by line.
- Generated files are exempt. Mark them as generated and say which script produces them.

### 3. READMEs form a chain

- The root README describes the whole project and links to the READMEs in sub-folders. Those link to
  READMEs in their own sub-folders, and so on.
- Add a README to any folder where someone browsing the repository on GitHub would want one.
- Each README is written for the place it sits in: what is in this folder, why, and where to go next.
  It links up to its parent and down to its children.
- Every update to the project updates the READMEs it affects, in the same pull request.
- **Before you answer a question or propose a change, read the READMEs from the root down to the
  folder in question.** That is how you get the context for that part of the project.

### 4. One phase at a time

- Work follows the phases in the [Master Plan](MASTER_PLAN.md). Do not start a phase until Brice has
  given the go-ahead for it.
- Questions marked **Open** in the Master Plan are Brice's to decide. Offer options and a
  recommendation. Do not settle them quietly in code.

## Conventions that follow from the plan

These come from the requirements in the Master Plan. They are repeated here because they affect
almost every change.

- **Separation of concerns.** Each folder, file and component has one job. Be deliberate about where
  a new file goes. If it does not fit the documented structure, say so in the pull request.
- **Styling is Tailwind.** Use utility classes, including arbitrary values such as `w-[150px]`. Keep
  custom CSS to what Tailwind cannot express. Themes and light/dark also go through Tailwind.
- **Server calls go through one place.** The front end reaches the server only through the small set
  of shared request functions, never with a `fetch` inside a component.
- **API contracts stay small.** Prefer an endpoint that does one thing with a lean request and
  response.
- **Content lives in Umbraco.** Text, links and media that Brice may want to change are content, not
  hard-coded strings.
- **New document types and data types go in the data structure map first**, with their aliases, before
  they are created in Umbraco.

## Public repository

Anyone can read this repository, its history and its pull requests. Never commit:

- Brice's phone number, email address or home address
- API keys, connection strings, signing keys, tokens or passwords
- the source PDFs of the resume or LinkedIn profile

## Before you open a pull request

- [ ] The branch is not `main`, and the base branch is the right one.
- [ ] Hand-written functions, methods and classes have description comments.
- [ ] READMEs from the root down to the changed folders are still true.
- [ ] Relative links in changed Markdown files work.
- [ ] Nothing from the "Public repository" list is in the diff.
- [ ] The description says what changed and what Brice needs to decide, if anything.
