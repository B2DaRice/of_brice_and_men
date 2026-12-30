# Content roadmap

Every page, section and control planned for the first pass, and the type each piece of content falls
into.

Up: [docs](README.md). Evidence: [content analysis](content-analysis.md). Types:
[data structure map](data-structure-map.md).

**How to read it:** names in `code` are aliases from the data structure map. Copy marked *proposed* is
a draft for Brice to change. The demos and interactions are proposals too. Nothing here sets colors,
fonts or layout, because the design language comes later.

**Contents**

1. [Site map](#1-site-map)
2. [On every page](#2-on-every-page)
3. [Home](#3-home)
4. [Skills](#4-skills)
5. [API](#5-api)
6. [Resume and contact](#6-resume-and-contact)
7. [Sign in and the signed-in area](#7-sign-in-and-the-signed-in-area)
8. [Interactive demos](#8-interactive-demos)
9. [Content to create](#9-content-to-create)
10. [Build order](#10-build-order)
11. [Decisions for Brice](#11-decisions-for-brice)

## 1. Site map

```mermaid
flowchart TB
  home["Home<br/>/"] --> skills["Skills<br/>/skills"]
  home --> api["API<br/>/api"]
  home --> resume["Resume<br/>/resume"]
  home --> contact["Contact<br/>/contact"]
  home --> signin["Sign in<br/>/sign-in"]
  signin --> members["Signed-in area<br/>/members"]
  skills --> skill["One page per skill<br/>/skills/react and so on"]
```

| Page | Type | Who it is mainly for |
| --- | --- | --- |
| Home | `homePage` | Everyone |
| Skills | `skillsPage` | Developers and hiring managers |
| One skill | `skillPage` | Developers |
| API | `contentPage` | Developers |
| Resume | `contentPage` | Hiring managers |
| Contact | `contentPage` | Hiring managers |
| Sign in | `contentPage` | Curious visitors |
| Signed-in area | `contentPage` | Curious visitors |
| Not found | `contentPage` | Anyone who took a wrong turn |

Most pages share one type. What makes them different is the sections they hold, so adding a page needs
no new type and no new code.

## 2. On every page

### Header

Comes from `siteHeader`, set in `siteSettings`.

| Part | Content | Type | Behavior |
| --- | --- | --- | --- |
| Skip link | "Skip to content" | Front end only | Appears on keyboard focus |
| Name or logo | Site name, or the logo when there is one | `siteName`, `siteLogo` | Goes home |
| Navigation | Skills, API, Resume, Contact | `navItem` | Marks the current page. Becomes a menu on small screens |
| Repository link | "View the code" | `externalLink`, picked in `repositoryLink` | Opens the root README on GitHub |
| Theme switcher | Theme, and light, dark or system | `showThemeSwitcher` turns it on | Starts on system. Remembers the visitor's choice |
| Sign in | "Sign in", or "Signed in" with a way out | `showSignIn` turns it on | Goes to the page set in `signInPage` |

### Footer

Comes from `siteFooter`, set in `siteSettings`.

| Part | Content | Type |
| --- | --- | --- |
| Closing line | *Proposed:* "Built in the open. The code behind this page is on GitHub." | `footerText` |
| Links | Same pages as the header | `navItem` |
| Profiles and repository | Every link placed in the footer | `externalLink` |
| Copyright | Brice's name, with the current year | `copyrightName` |

### The repository link

The link is one `externalLink` node. Both header and footer read it, so changing it in the backoffice
changes it everywhere.

Contextual links come later, and the content is ready for them. Pages have a `repoPath` property, and
so do demos, diagrams and code samples. When it is filled in, the front end can link to that folder,
where GitHub shows its README.

### States that need words

These are written once in the front end and reused: loading, empty list, could not reach the server,
form error, sent, signed out, session expired.

### Search and sharing

Every page has a title, a description and a sharing image from `seoComposition`. Sign in, the signed-in
area and Not found are hidden from search engines.

## 3. Home

**Goal:** in one minute a visitor knows what kind of developer Brice is and where to look next. It reads
like a cover letter with the proof built in.

| # | Section | Content | Type | Interaction |
| --- | --- | --- | --- | --- |
| 1 | Opening | Name, title, one sentence, two links | `heroSection` | **"What brings you here?"** Hiring, reading the code, or just looking. The sentence and the links change to match |
| 2 | Letter | Who Brice is as a developer, and why | `richTextSection` | **Phrases that back themselves up.** Selecting a marked phrase opens the fact behind it |
| 3 | Three strengths | Build once and reuse, modernize without breaking, connect the pieces | `cardGridSection` with `card` | Each card holds a small `demo` that shows its point |
| 4 | Results | Three or four numbers | `statsSection` with `stat` | Each number links to the job it came from |
| 5 | How this page reached you | Browser, front end, API, Umbraco and back | `demoSection` | **Request path.** A step through the real request for this page, with its real timing |
| 6 | Path so far | Timeline of roles | `resumeEntriesSection`, Timeline layout | Selecting a role shows its summary and links to the resume |
| 7 | Closing | Invitation to get in touch | `callToActionSection` | |

### Opening, proposed copy

> **Brice Garlick**
> Senior full stack engineer. I build the shared pieces that other developers build on.

| Option (`audienceOption`) | Message | Links |
| --- | --- | --- |
| I'm hiring | "Ten-plus years, from front end architecture and .NET platforms to mentoring." | Resume, Contact |
| I'm a developer | "Everything here is open. Read the code, call the API, take it apart." | Skills, API |
| Just looking | "Start with a demo. They are the fun part." | Skills |

### Letter, proposed copy

Marked phrases are in bold. Each is an `evidencePhrase`.

> I like building things that make the next thing easier to build. At the City of Boise I designed and
> built **two shared packages** that give the city's websites the same components, and **cut the time it
> takes to deliver one across sites by about 70 to 80 percent**.
>
> A lot of my work starts with something that already exists and has to keep working. I have moved
> **six existing websites onto shared components without losing their content**, taken Umbraco from version
> 7 to 13, and **replaced cookie sign-in with tokens**.
>
> I also teach. I am an **adjunct professor of computer science at Boise State**, and I have reviewed
> code, led sprints and mentored developers along the way.
>
> *[Brice: a few sentences on why you do this work and what you want to do more of.]*

| Phrase | What it opens | Link |
| --- | --- | --- |
| two shared packages | What the packages hold: front end components and back end functionality | Reusable platforms page |
| cut the time... | How: shared libraries and automated releases with GitHub Actions | CI/CD page |
| six existing websites... | Schema migrations that kept content and site-specific identifiers | Modernizing page |
| replaced cookie sign-in... | JWT, with a proxy layer as a fallback, at Rural Sourcing | API security page |
| adjunct professor... | Since August 2025. Course materials, projects and assessments | Resume |

### Three strengths

| Card | Text, proposed | Demo |
| --- | --- | --- |
| Build once, use everywhere | "One component, many sites. Change it here and watch them all follow." | `update-once` |
| Modernize without breaking | "Old on the left, new on the right, same content all the way through." | `before-after` |
| Connect the pieces | "Content goes in as data and comes out as a page. Edit it and see." | `content-to-component` |

## 4. Skills

### Overview page

| # | Section | Content | Type |
| --- | --- | --- | --- |
| 1 | Introduction | *Proposed:* "Each page has a short explanation, something to try, and a pointer to where this site does the same thing." | `pageIntro` |
| 2 | Table of contents | One entry per child page, with its title and intro | Built from the `skillPage` children |
| 3 | Everything else | All skills by category, linked where a page exists | `skillListSection` |

**Table of contents or tabs?** Recommendation: a table of contents, with a page for each skill. On a
skill page it stays beside the text as navigation, and becomes a menu on small screens. Each skill then
has an address that can be shared, and each request brings back only one skill.

### Every skill page has the same shape

| # | Section | Type | Needed? |
| --- | --- | --- | --- |
| 1 | What it is, and how Brice has used it | `richTextSection` | Always |
| 2 | Something to try, **or** a diagram to step through | `demoSection` or `diagramSection` | One of them |
| 3 | The code behind it | `codeSampleSection` | Optional |
| 4 | Used on this site | `siteExampleSection` | When this site uses the skill |
| 5 | Where Brice used it | `resumeEntriesSection`, filtered by the skill | Always, filled in automatically |

### First pass: eight skills

Chosen from the [evidence table](content-analysis.md#3-skills-and-the-evidence-for-them).

| Skill page | What the text covers | Try it or see it | Used on this site |
| --- | --- | --- | --- |
| **React and component architecture** | Dashboards at Fortress, the Redux portal at AppDetex, Next.js work since. Small parts, clear jobs | `component-playground`: change a component's options and watch the result and its code change | The whole front end |
| **Vue** | Backoffice modules at the City of Boise. Where it feels different from React | `same-component`: one component written in React and in Vue, side by side | The Vue front end, once it exists |
| **C# and .NET APIs** | Microservice APIs at Solid State, APIs and data models in freelance work, packages at the city | `api-request`: send a request and follow it through the server | API page |
| **Umbraco and headless content** | Upgrades from 7 to 13, custom backoffice modules, schema migrations | `content-to-component`: edit the content as JSON and see the page part it becomes | Every page |
| **Reusable component platforms** *(architecture)* | Why shared packages, what goes in them, and what changes for the teams that use them | Diagram, plus `update-once`: release a new version and watch sample sites pick it up | The component library |
| **Modernizing legacy systems** *(architecture)* | Moving in steps, keeping content and identifiers safe, always having a way back | Diagram, plus `before-after` | Theme and content structure |
| **API security** | Cookies to JWT, CORS and the proxy fallback at Rural Sourcing | `token-inspector`: open a sample token, change it, and see it rejected. `cors-check`: see which origins get through | Sign in, and every request the site makes |
| **CI/CD** *(architecture)* | Release workflows at the city, trunk-based work at Fitted, separate deployments at Rural Sourcing | Diagram, then `pipeline-map` once this site has a pipeline: its real steps and latest result | This repository |

### Next in line

AI-assisted development, data and integration, testing and accessibility, mentoring and teaching,
Svelte, React Native. They use the same shape, so each is content plus one demo.

AI-assisted development is the strongest candidate to move up. This repository is its own example, with
rules and READMEs that agents follow.

## 5. API

**Goal:** a developer can call the real server from the page and understand what came back.

| # | Section | Content | Type |
| --- | --- | --- | --- |
| 1 | Introduction | What the API is, and that these are live requests | `richTextSection` |
| 2 | Explorer | Grouped endpoints, the request form and the response | `apiExplorerSection` |
| 3 | How it is put together | Small endpoints, small contracts, any front end | `diagramSection` |

**Controls in the explorer**

| Control | What it does |
| --- | --- |
| Endpoint list | Groups with method, path and a short description. Can be filtered |
| Parameters and headers | A field for each one the endpoint accepts, with required ones marked |
| JSON body | An editor with a starting example. Points out invalid JSON before sending |
| Send, Reset | Sends the request, or puts the example back |
| Response | Status, time, size, headers and formatted JSON |
| Copy | The request as `curl` or `fetch` |

**Groups to start with**

| Group (`endpointGroup`) | Shows |
| --- | --- |
| Content | Reading pages and resume entries |
| Site | Settings, navigation, and the list of supported components if that endpoint is built |
| Try it | Endpoints made for visitors to send JSON to. They check it and answer, and store nothing |
| Signed-in only | The same request, refused without a sign-in and answered with one |

**What this means for the server roadmap**

- Umbraco's own Swagger page is switched off in production by default, and Umbraco advises against
  turning it on. So this page is something we build, and the server decides which endpoints it lists.
  ([Umbraco: API versioning and OpenAPI](https://docs.umbraco.com/umbraco-cms/17.latest/extend-your-project/server-side-extensions/api-versioning-and-openapi))
- Every endpoint documented for Umbraco's Content Delivery API is a GET. Anything visitors send JSON
  to needs an endpoint of our own.
  ([Umbraco: Content Delivery API](https://docs.umbraco.com/umbraco-cms/17.latest/develop-with-umbraco/headless-and-apis/content-delivery-api))
- Paths and contracts come from the server. `endpointReference` adds only the friendly description and
  the example, so the two cannot drift apart.
- Endpoints open to visitors need limits on size and on how often they can be called.

## 6. Resume and contact

### Resume

**Goal:** the long version of Brice's work history, easy to scan and easy to update.

| # | Section | Content | Type | Interaction |
| --- | --- | --- | --- | --- |
| 1 | Profile | Short summary, with a link to download the resume | `richTextSection` | |
| 2 | Experience | Every job | `resumeEntriesSection`, kind "Work" | Filter by skill. Expand for all highlights |
| 3 | Teaching | Boise State | `resumeEntriesSection`, kind "Teaching" | |
| 4 | Education | Degree | `resumeEntriesSection`, kind "Education" | |
| 5 | Earlier experience | Before 2015, one line each | `resumeEntriesSection`, kind "Earlier experience" | Closed at first |
| 6 | Skills | Everything by category | `skillListSection` | Links to skill pages |

**To add a job:** create one `resumeEntry` in the data folder. It then appears on the resume, in the
home page timeline and on the page of every skill it lists, in date order.

The download is a file in the media library. It must be a version without a phone number or email
address.

### Contact

| # | Section | Content | Type |
| --- | --- | --- | --- |
| 1 | Introduction | *Proposed:* "The quickest way to reach me is the form. I read everything that comes in." | `richTextSection` |
| 2 | Form | See below | `contactFormSection` |
| 3 | Elsewhere | LinkedIn and GitHub | `externalLinksSection` |

| Field | Control | Required |
| --- | --- | --- |
| Name | Text | Yes |
| Email | Email | Yes, so Brice can answer |
| What is this about? | Choice, from `reasons`: a role, a project, a question about the code, something else | No |
| Message | Long text, with a character count | Yes |
| Hidden field | Catches automated spam. People never see it | |

The page says what happens to a message: it is sent to Brice and not stored on the site.

## 7. Sign in and the signed-in area

### Sign in

One `signInSection`, in two steps:

1. **Ask for a code.** An email field and a "Send me a code" button. The answer is the same whether or
   not the address has been used before.
2. **Enter the code.** One field that accepts a pasted code, the time left, and "Send a new one".

It needs messages for a wrong code, an expired code and too many tries.

### Signed-in area, proposed content

The area exists so that people can see the security work. So the content is the security itself.

| # | Section | Content | Type |
| --- | --- | --- | --- |
| 1 | You are in | What just happened, step by step | `diagramSection` |
| 2 | Your session | `session-inspector`: what the session holds, when it ends, and a button to end it now | `demoSection` |
| 3 | The locked door | `protected-request`: the same request sent with and without the session | `demoSection` |
| 4 | What we kept | A plain list of what is stored about you, and for how long | `richTextSection` |

### Is there a reason to save user data?

**Not that I can find.** Nothing planned needs a profile, a history or saved preferences. A code needs
to be remembered only until it is used or runs out, and a theme choice can stay in the visitor's
browser.

One thing to settle in the server roadmap: Umbraco has its own accounts for site visitors, called
members, and those are stored in the database. Umbraco's documentation for signing members in to a
headless site describes a login page and a token exchange, and does not mention one-time codes. A small
sign-in of our own may fit better and store less.
([Umbraco: protected content](https://docs.umbraco.com/umbraco-cms/17.latest/develop-with-umbraco/headless-and-apis/content-delivery-api/protected-content-in-the-delivery-api),
[Umbraco: members](https://docs.umbraco.com/umbraco-cms/17.latest/manage-and-publish-content/users-and-members/members))

## 8. Interactive demos

Each demo is a front end component with a key. A `demo` block places it on a page and supplies its
words and starting data. Every demo works with a keyboard and has a text alternative.

| Key | What visitors do | Appears on | Needs the server? |
| --- | --- | --- | --- |
| `request-path` | Step through the request that loaded the page | Home | Yes |
| `update-once` | Change one component and watch sample sites follow | Home, Reusable platforms | No |
| `before-after` | Slide between an old and a new version of the same content | Home, Modernizing | No |
| `content-to-component` | Edit content as JSON and see it rendered | Home, Umbraco | No |
| `component-playground` | Change a component's options, see the result and the code | React | No |
| `same-component` | Compare one component in two frameworks | Vue | No |
| `api-request` | Send a request and follow it through the server | C# and .NET | Yes |
| `token-inspector` | Open a sample token, change it, see it rejected | API security | No |
| `cors-check` | Pick an origin and see whether the server allows it | API security | No, simulated |
| `pipeline-map` | See the steps and latest result of this site's pipeline | CI/CD | After phase 10 |
| `session-inspector` | See what the session holds, and end it | Signed-in area | Yes |
| `protected-request` | Send a request with and without the session | Signed-in area | Yes |

**The "Under the hood" control** can sit on any section or demo. It shows the document type, the JSON
it came from and, later, a link to the code. It is part of the front end and needs no type.

## 9. Content to create

### Pages

| Node | Type | Sections, in order |
| --- | --- | --- |
| Home | `homePage` | `heroSection`, `richTextSection`, `cardGridSection`, `statsSection`, `demoSection`, `resumeEntriesSection`, `callToActionSection` |
| Skills | `skillsPage` | `skillListSection` |
| Skills / eight pages | `skillPage` | `richTextSection`, `demoSection` or `diagramSection`, `codeSampleSection`, `siteExampleSection`, `resumeEntriesSection` |
| API | `contentPage` | `richTextSection`, `apiExplorerSection`, `diagramSection` |
| Resume | `contentPage` | `richTextSection`, `resumeEntriesSection` four times, `skillListSection` |
| Contact | `contentPage` | `richTextSection`, `contactFormSection`, `externalLinksSection` |
| Sign in | `contentPage` | `signInSection` |
| Signed-in area | `contentPage` | `diagramSection`, `demoSection` twice, `richTextSection` |
| Not found | `contentPage` | `richTextSection`, `callToActionSection` |

### Data and settings

| Node | Type | How many |
| --- | --- | --- |
| Data | `dataFolder` | 1, with a folder inside for each kind below |
| Site settings | `siteSettings`, with `siteHeader` and `siteFooter` | 1 |
| Resume entries | `resumeEntry` | 10 from the resume, plus up to 4 earlier ones |
| Skills | `skill` | About 30, from the [evidence table](content-analysis.md#3-skills-and-the-evidence-for-them) |
| Links | `externalLink` | 3: this repository, GitHub, LinkedIn |
| Themes | `theme` | None until themes become content |

### Media

| Item | Used by |
| --- | --- |
| Resume file without contact details | Resume |
| Diagrams, each in a light and a dark version | Skill pages, API, signed-in area |
| Sharing image | `siteSettings` |
| Logo and portrait, both optional | `siteSettings`, Home |

## 10. Build order

Home comes first, as the Master Plan asks. Each step leaves something that can be tested on its own.

| Step | Build | Types it adds | What to test |
| --- | --- | --- | --- |
| 1 | Page frame: header, footer, themes, repository link | `homePage` with its compositions, `dataFolder`, `siteSettings`, `siteHeader`, `siteFooter`, `navItem`, `externalLink`, `sectionSettings` | Edit the menu in Umbraco and see it change. Switch between light, dark and system |
| 2 | Home: opening, letter, closing | `heroSection`, `audienceOption`, `richTextSection`, `evidencePhrase`, `callToActionSection`, `sectionHeaderElement` | The "What brings you here?" choice and the marked phrases |
| 3 | Resume entries, and the resume page | `contentPage`, `resumeEntry`, `skill`, `resumeEntriesSection`, `skillListSection` | Add a job once and see it on both pages |
| 4 | Home: strengths, results, request path | `cardGridSection`, `card`, `statsSection`, `stat`, `demoSection`, `demo`, `repoReferenceElement` | The first four demos |
| 5 | Skills, starting with React | `skillsPage`, `skillPage`, `diagramSection`, `diagramStep`, `codeSampleSection`, `codeSample`, `siteExampleSection` | One complete skill page, then the other seven as content plus a demo each |
| 6 | Contact | `contactFormSection`, `externalLinksSection` | A message that arrives |
| 7 | API page | `apiExplorerSection`, `endpointGroup`, `endpointReference` | Send JSON and read the answer |
| 8 | Sign in and the signed-in area | `signInSection` | The full round trip, plus wrong and expired codes |

## 11. Decisions for Brice

Each has a recommendation, and the roadmap is written as if it were accepted. Changing one is a small
edit.

| # | Decision | Recommendation |
| --- | --- | --- |
| 1 | Are these the right eight skills for the first pass? ([section 4](#4-skills)) | Yes. AI-assisted development is the first to swap in |
| 2 | Table of contents or tabs for skills? ([section 4](#4-skills)) | Table of contents, with a page for each skill |
| 3 | Where does the repository link go? ([section 2](#2-on-every-page)) | Header and footer, from one content node |
| 4 | Does the contact form send an email or a text? | Email. It carries longer messages and a reply address, and sign-in codes can use the same service |
| 5 | What is in the signed-in area? ([section 7](#7-sign-in-and-the-signed-in-area)) | The session itself and a protected request |
| 6 | Do jobs from before 2015 go on the resume page, and the Air Force? ([content analysis](content-analysis.md#2-experience)) | The internship and the transportation department, one line each. The Air Force is Brice's call |
| 7 | What goes in the last paragraph of the letter? ([section 3](#3-home)) | Only Brice can write it |
