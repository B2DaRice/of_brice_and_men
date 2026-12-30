# of_brice_and_men

The personal website and developer portfolio of **Brice Garlick**, a senior full stack engineer in the
Boise, Idaho area who works mostly with React, Vue, C#, .NET and Umbraco.

The site shows what Brice can do as a developer, and so does this repository. The code is meant to be
as readable as the pages it produces, so feel free to look around.

> **Status: planning.** There is no application code yet. The [Master Plan](MASTER_PLAN.md) shows what
> is coming and in what order, and the [content roadmap](docs/content-roadmap.md) describes every page.

## What the site will be

| Page | What it is for |
| --- | --- |
| **Home** | An introduction to Brice as a developer, with interactions tied to what the page is explaining. |
| **Skills** | One entry per skill: what it is, how Brice has used it, and something to try or an architecture diagram. |
| **API** | A list of the server's endpoints that visitors can call with their own JSON, much like Swagger. |
| **Resume** | The long version of Brice's work history. |
| **Contact** | Links to LinkedIn and GitHub, and a form that reaches Brice directly. |

There will also be a section for signed-in visitors, opened with a one-time code. Pages for music and
art come later.

## How it will be built

```mermaid
flowchart LR
  visitor(("Visitor")) --> react["React front end<br/>TypeScript, Tailwind"]
  react -- "HTTPS, CORS" --> umbraco["Umbraco 17 server<br/>headless CMS and API"]
  brice(("Brice")) -- "edits content" --> umbraco
```

- **The server and the front end are separate projects** and are deployed separately. Umbraco 17 holds
  the content and serves it through small, focused endpoints.
- **A front end is a component library in one framework.** React is first. Vue is planned next,
  against the same server.
- **Every theme has a light and a dark variant**, and the site follows the visitor's system setting.
- **Content is content.** Text, links and resume entries live in the CMS, not in the code.

## Find your way around

Every folder worth explaining has its own README. Start here and follow the links down.

| Where | What you will find |
| --- | --- |
| [MASTER_PLAN.md](MASTER_PLAN.md) | All requirements, the roadmap by phase, and the questions still open |
| [docs](docs/README.md) | What is on each page, and the content model behind it |
| [CLAUDE.md](CLAUDE.md) | The working rules for this repository, written for AI agents and useful to people too |
| [LICENSE](LICENSE) | MIT |

Folders for the React front end and the Umbraco server are added in
[phase 6](MASTER_PLAN.md#phase-6-create-the-projects) of the plan.

## How changes are made

- Work happens on feature branches and reaches `main` through pull requests that only Brice approves.
- Functions, methods and classes written by hand carry a description comment.
- READMEs are updated in the same pull request as the thing they describe.

The full rules are in [CLAUDE.md](CLAUDE.md).
