# Master Plan

Everything asked for the site, merged into one roadmap. The [root README](README.md) is the short
version, and [CLAUDE.md](CLAUDE.md) has the working rules.

**How to read it**

| Mark | Meaning |
| --- | --- |
| **Decided** | Brice has said this is how it should be. |
| **Open** | Brice left it undecided, or it still needs an answer. Nobody settles it but Brice. |
| **Later** | Wanted, but not in the first pass. |

Unmarked requirements are decided. Notes that start with "Suggestion" come from Claude and are not
requirements.

**Contents**

1. [Purpose](#1-purpose)
2. [Architecture](#2-architecture)
3. [Themes and design](#3-themes-and-design)
4. [Pages](#4-pages)
5. [Sign-in and user data](#5-sign-in-and-user-data)
6. [Data structure map](#6-data-structure-map)
7. [Roadmap](#7-roadmap)
8. [Open questions](#8-open-questions)
9. [Later](#9-later)

---

## 1. Purpose

- A personal website that works as a developer portfolio. It shows Brice's skills to other
  developers, hiring managers and anyone else looking.
- The code is on show too. It must be at least as readable as the site itself.
- Everything is divided by clean separation of concerns, with a deliberate file structure and stack
  architecture.
- The content comes from Brice's resume and LinkedIn profile. The first pass covers the most salient
  skills for a portfolio, not everything Brice can do.
- The first pass is the portfolio only. Sections for personal pursuits (saxophone, guitar, art) come
  [later](#9-later).
- Content is planned before code: first a content roadmap, then architecture roadmaps for what has to
  be built to deliver that content. The content decides how files, pages, projects and components are
  structured.

---

## 2. Architecture

```mermaid
flowchart LR
  subgraph clients["Front ends, each deployed on its own"]
    react["React + TypeScript<br/>(first)"]
    vue["Vue<br/>(later)"]
    other["Any other framework<br/>(later)"]
  end
  subgraph server["Server, deployed on its own"]
    api["Small HTTP endpoints"]
    cms["Umbraco 17<br/>headless CMS and backoffice"]
  end
  react -- "HTTPS, CORS" --> api
  vue -. "HTTPS, CORS" .-> api
  other -. "HTTPS, CORS" .-> api
  api --- cms
```

### 2.1 Server

- The server is deployed separately from every front end. Front ends reach it with HTTPS requests,
  under CORS rules.
- Umbraco 17 is the headless server and CMS for the content.
- It can serve any front end that sends the correct request headers and the correct body or
  parameters.
- Endpoints are as atomic as makes sense, so each data contract stays small and manageable. Lean and
  readable is the default. Some contracts may need to be larger, for example when updating certain
  kinds of complex data.
- To start, the Umbraco backoffice is served exactly as Umbraco ships it, with no custom backoffice
  markup. Doing more with it is a [later](#9-later) option.

### 2.2 Front ends

- A front end is essentially a component library in one framework. There is one project per framework.
- React comes first. Vue follows once the React library is built up.
- React stack: React with TypeScript, and Tailwind for styling and theming.
- **Styling goes through Tailwind classes.** Custom CSS is kept to a minimum in favor of Tailwind
  classes, including arbitrary values such as `w-[150px]`. Themes and light/dark settings go through
  Tailwind too.
- **Requests go through one central point.** Only a couple of global functions make nearly all the
  calls to the Umbraco server. At minimum they take the endpoint, the request method, and the body or
  parameters. If the server changes, only one or two places need to change.
- Components are as atomic as makes sense, which makes theming and API calls easier to handle.

### 2.3 How front ends learn which components exist (Open)

The server more or less defines which components can be built. Two approaches are on the table. Brice
wants to revisit this **after the first front end is built up**.

| Approach | How it works | Concern |
| --- | --- | --- |
| **A. Components endpoint** | An endpoint returns JSON listing the components the server supports. Each front end has a "build components" workflow that takes the list and builds each one for its framework. | May be more trouble than it is worth. |
| **B. Components kept on the server** | The server holds the component files for each framework and serves the right ones to each front end. | More files to maintain by hand instead of building them procedurally. |

---

## 3. Themes and design

### 3.1 Themes

- Everything on the site is themeable.
- The first theme is a basic one with a light and a dark variant.
- More themes can be created later. **Every theme has both a dark and a light variant.**
- The code resolves two things separately: which theme is chosen, and whether the light or dark
  variant applies. The visitor's browser picks up light or dark from their system settings.
- **Open:** how themes are implemented. Brice is open to suggestions. The fixed point is a basic light
  and dark theme to start with.

### 3.2 Design language

- The site should look really nice and slick.
- One design language covers the whole site, and each page and component more or less follows it.
- The design is the least settled part of the project. Research on other professional developer
  portfolios comes first: how they look, and what they have in common.
- For now, settle on a design language Brice likes. Customizing comes after.
- **Later:** some of the design language could become content in Umbraco instead of fixed styling
  decisions, if it makes sense to extract it.

### 3.3 Design files

- The site has a comprehensive design library for its components and pages. The front end's styling is
  based on these files.
- The files follow graphic design best practice for websites, organized so that most people with any
  experience can find their way around.
- **Open:** the tool. Figma and UXPin were mentioned, and something else is possible.
- They live in the front end project for now. **Later:** they may move to the server project, since
  they apply to every front end.

---

## 4. Pages

### 4.1 On every page

- A header component, a footer component and a content section, at minimum.
- A way to go straight to the repository on GitHub.
  - First pass: one link to the repository root, so it opens on the root README.
  - **Later:** contextual links that open the README for the part of the site being viewed.
  - **Open:** where the link goes. It may make more sense as a content node in the Umbraco backoffice
    than as anything hard-coded.

### 4.2 Home

- An informative introduction to Brice as a developer. Think of a cover letter, or the part of an
  application that says why someone wants to work there.
- Neat interactions on the page that relate to what the page is explaining at that point.

### 4.3 Skills

- A table of contents, or tabs, with one entry for each skill on show. **Open:** which of the two.
- For each skill:
  1. Some text about the skill and how Brice has used it.
  2. An interactive element that demonstrates it.
- If the site itself uses the skill, the example can be smaller, with extra content that points to a
  part of the site that also uses it.
- Skills can be architectural, with nothing specifically interactive to show. Those can use
  infographics, architecture maps or similar where they apply.

### 4.4 API

- A page where visitors interact with the server directly, much like Swagger.
- It lists the endpoints. Visitors type JSON into input boxes, the server processes it, and the page
  shows the result.

### 4.5 Resume

- A long-form version of Brice's resume, similar to a LinkedIn profile.
- Built from reusable document types and data types, so Brice can easily update entries and add new
  ones.

### 4.6 Contact

- Links to LinkedIn and GitHub at least. These are probably content nodes of broader document types.
- A form right on the page that sends Brice an email or a text. **Open:** which of the two.

---

## 5. Sign-in and user data

- Sign-in uses one-time passwords: a short-lived code, received by email or text and entered each
  time. **Open:** email, text or both.
- There is a section for signed-in visitors only, so people can see that the security works.
  **Open:** what it contains.
- Nobody's actual data needs to be stored long-term. The aim is to avoid having to wire in security
  and encryption for user data, for now.
- **Open:** if there turns out to be a good reason to save user data, raise it with Brice, who is open
  to it.

---

## 6. Data structure map

A complete list of the document types and data types to create in Umbraco before content can be
created. It is basically an architectural diagram of them.

- **It starts empty** and grows as each roadmap is written. Types that practically every Umbraco site
  uses can be added at the start.
- Nearly all content has to come through something at the root, so the map can begin with "Home" and/or
  "Data Folder" document types, unless Umbraco now uses something else at the root by default.
- Types are sorted into buckets for separation of concerns. The exact buckets are flexible. The
  starting idea:

  ```text
  {
    doctypes:  { compositions: [], elements: [], pages: [], templates: [], etc. },
    datatypes: { primitive: [], blocklist: [], listViews: [], etc. }
  }
  ```

- Each document type and data type lists every property alias and the data type it connects to.
- Whenever a roadmap plans a new type, its alias goes into that roadmap. Every piece of content that
  has to be created names the type it falls into, whether it displays actual content, a block list, a
  containing component or a page, or configures the website.
- Types are generalized wherever it makes sense, to reuse as much as possible.
- Nothing is created in Umbraco from the map until the [build phase](#phase-9-build-page-by-page).

---

## 7. Roadmap

Each phase ends with a pull request for Brice to review, and the next phase starts on Brice's
go-ahead. The exception is phases 1 to 3, which were asked for together and share one pull request.

| Phase | Result | Status |
| --- | --- | --- |
| [0. Repository setup](#phase-0-repository-setup) | Rules, root README, this plan | In review |
| [1. Content analysis](#phase-1-content-analysis) | [What the resume and LinkedIn give us to work with](docs/content-analysis.md) | In review |
| [2. Data structure map](#phase-2-data-structure-map) | [The map](docs/data-structure-map.md), started and then extended in every later phase | In review |
| [3. Content roadmap](#phase-3-content-roadmap) | [Every page, section and control](docs/content-roadmap.md), with its types | In review |
| [4. Front end roadmap](#phase-4-front-end-and-component-architecture-roadmap) | Component architecture for React | Waiting |
| [5. Server API roadmap](#phase-5-server-side-api-roadmap) | Endpoints, contracts and backoffice | Waiting |
| [6. Create the projects](#phase-6-create-the-projects) | Empty, running React and Umbraco projects | Waiting |
| [7. Design analysis](#phase-7-design-analysis) | Findings from other portfolios and a proposed design language | Waiting |
| [8. Design files](#phase-8-design-files) | The design library | Waiting |
| [9. Build](#phase-9-build-page-by-page) | The site, one testable part at a time | Waiting |
| [10. Certificate and deployment](#phase-10-certificate-deployment-and-cicd) | The live site, with CI/CD | Waiting |

### Phase 0: Repository setup

- Create the first feature branch.
- Put the working rules in [CLAUDE.md](CLAUDE.md), so every agent used here knows them.
- Describe the site in the root README.
- Merge all requirements into this plan.

### Phase 1: Content analysis

- Read the resume and the LinkedIn profile.
- Add any other content that would be useful for what the site is meant to do.

### Phase 2: Data structure map

- Create the map as described in [section 6](#6-data-structure-map), empty apart from types that every
  Umbraco site needs.
- It is not a one-off phase. Phases 3, 4 and 5 all add to it.

### Phase 3: Content roadmap

- List all the content wanted on the site: pages, sections, user controls and so on.
- Start filling the data structure map from it, generalizing wherever it makes sense.

### Phase 4: Front end and component architecture roadmap

- React only.
- Components as atomic as makes sense, for theming and API calls.
- Flesh out the document types and data types further, now that the page structure is more concrete.

### Phase 5: Server-side API roadmap

- The endpoints and their contracts, following [section 2.1](#21-server).
- How the Umbraco backoffice is displayed. The starting point is the backoffice as Umbraco serves it.

### Phase 6: Create the projects

- One new folder for the React front end and one for the Umbraco 17 back end.
- A new project in each, in its own framework.
- Front end stack and central request functions as described in [section 2.2](#22-front-ends).

### Phase 7: Design analysis

- Research other professional developer portfolios online, as described in
  [section 3.2](#32-design-language).
- Propose a design language for the whole site.

### Phase 8: Design files

- Choose the tool, then build the design library described in [section 3.3](#33-design-files).

### Phase 9: Build, page by page

Front end and server are built up together. Whole components are finished one at a time, so Brice can
test small parts of the site instead of waiting for an entire project.

The [content roadmap](#phase-3-content-roadmap) sets the order, starting with the home page. For each
page, using the data structure map:

1. Create the document types and data types the page needs in the Umbraco backoffice, if they do not
   exist yet.
2. Build the front end component.
3. Add the headless API endpoint for that component, if it needs one.
4. Add the actual content.
5. Test it before moving on.

### Phase 10: Certificate, deployment and CI/CD

- Get a security certificate for the site.
- Deploy the finished site to Brice's container.
- Work out some form of CI/CD.

---

## 8. Open questions

| # | Question | Needed by |
| --- | --- | --- |
| 1 | How do front ends learn which components exist? ([2.3](#23-how-front-ends-learn-which-components-exist-open)) | After the first front end is built |
| 2 | How are themes implemented? ([3.1](#31-themes)) | Phase 4 |
| 3 | Which design tool? ([3.3](#33-design-files)) | Phase 8 |
| 4 | Where does the repository link sit, and is it a content node? ([4.1](#41-on-every-page)) | Phase 3 |
| 5 | Table of contents or tabs on the skills page? ([4.3](#43-skills)) | Phase 3 |
| 6 | Does the contact form send an email or a text? ([4.6](#46-contact)) | Phase 5 |
| 7 | Are one-time codes sent by email, text or both? ([5](#5-sign-in-and-user-data)) | Phase 5 |
| 8 | What is in the signed-in section? ([5](#5-sign-in-and-user-data)) | Phase 3 |
| 9 | Is there any reason to store user data? ([5](#5-sign-in-and-user-data)) | Phase 5 |

The content roadmap [recommends an answer](docs/content-roadmap.md#11-decisions-for-brice) to questions
4, 5, 6 and 8, and found [no reason to store user data](docs/content-roadmap.md#is-there-a-reason-to-save-user-data)
for question 9. They stay open until Brice decides.

**Suggestions to consider**

- **Move the design analysis earlier.** Phase 4 plans components and theming before phase 7 decides
  what they look like. Doing the design analysis first, or alongside phase 4, would avoid planning
  components twice.
- **Send codes and contact messages by email first.** Both features need the same thing: a way to send
  a message. Email covers both with one service, and text can be added later.

---

## 9. Later

- Sections for personal pursuits: saxophone, guitar and art.
- A Vue front end, once the React component library is built up, and then other frameworks.
- Contextual repository links that open the README for the current part of the site.
- Design language settings as content in Umbraco.
- Design files moved to the server project.
- More with the backoffice than Umbraco's own markup, if it makes sense.
- More themes, each with a light and a dark variant.
