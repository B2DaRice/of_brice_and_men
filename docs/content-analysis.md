# Content analysis

What Brice's resume and LinkedIn profile give the site to work with, and what the site still needs.

Up: [docs](README.md). Next: [content roadmap](content-roadmap.md), which turns this into pages.

**Sources:** the full stack resume (October 2026) and a PDF export of the LinkedIn profile (December
2026). Claims about experience come only from those two and from Brice, and dates follow the resume. Descriptions of side projects come
from their public READMEs.

**Contents**

1. [What stands out](#1-what-stands-out)
2. [Experience](#2-experience)
3. [Skills and the evidence for them](#3-skills-and-the-evidence-for-them)
4. [Numbers worth showing](#4-numbers-worth-showing)
5. [What the site still needs](#5-what-the-site-still-needs)
6. [More content worth adding](#6-more-content-worth-adding)
7. [Handle with care](#7-handle-with-care)

## 1. What stands out

Five themes run through the whole history. Together they say more than a list of technologies, so the
home page and the skills pages are organized around them.

| Theme | Evidence |
| --- | --- |
| **Builds what other developers build on** | Two shared .NET/Umbraco packages at the City of Boise. 20 reusable Svelte components at Solid State Operations. Reusable jQuery components there before that. |
| **Modernizes without breaking things** | Umbraco 7 to 13. Schema changes that kept content and identifiers intact on six existing sites. ExtJS 6 to 7. Cookies to JWT. Legacy functions to REST APIs. |
| **Works in the whole stack** | React, Vue, Svelte, AngularJS and React Native in front. C#, .NET, Node.js, PHP, SQL and MongoDB behind. |
| **Connects systems** | Tessitura ticketing and Strapi through Next.js and GraphQL. Webhooks and point-of-sale migration at Fitted. |
| **Makes teams better** | Teaches computer science at Boise State. Primary frontend resource at the City of Boise. Led sprints and reviews at Fortress. Mentored a junior developer at Rural Sourcing. |

One more is newer and worth showing: **AI-assisted development.** Brice created AI skillsets at the
City of Boise that support component integration tests, documentation updates and finding accessibility
issues. This repository works in a similar way, with rules that agents read before they change
anything.

## 2. Experience

Each row becomes one [`resumeEntry`](data-structure-map.md#resumeentry).

| Organization | Role | Dates | Best material |
| --- | --- | --- | --- |
| City of Boise | Senior Full Stack Engineer | Sep 2024 to present | Shared packages, 70-80% faster delivery, six-site migration, Umbraco 7 to 13, backoffice modules in Vue and AngularJS, AI skillsets, reviews and training |
| Boise State University | Adjunct Professor, Computer Science | Aug 2025 to present | Course materials, projects and assessments built on applied problem-solving, mentoring undergraduates |
| Freelance | Senior Full Stack Engineer | May 2023 to Sep 2024 | Tessitura and Strapi through Next.js, GraphQL, 15 refactored components, C# APIs, data models and SQL |
| Fitted, Inc. | Senior Full Stack Engineer | Jan 2023 to May 2023 | Point-of-sale migration, webhooks, React Native components, Google Cloud, trunk-based Git |
| Rural Sourcing | Senior Software Developer | Oct 2021 to Dec 2022 | ExtJS upgrade, API deployment split out with Webpack, 12 functions turned into REST APIs, CORS middleware, cookies to JWT, proxy layer, managed a junior developer |
| Solid State Operations | Senior Full Stack Developer | Mar 2021 to Oct 2021 | Svelte app over .NET microservices, 20 reusable components, service workers, C# APIs, Tailwind |
| Fortress Information Security | Full Stack Developer, then Senior Developer (Jun 2020) | Jan 2018 to Mar 2021 | React and Meteor dashboards, MongoDB aggregations about 30% faster, led sprints and reviews |
| AppDetex | Full Stack Developer | Dec 2016 to Jan 2018 | React portal with Redux and Thunk, jQuery and Backbone upkeep, 7 PHP endpoints, SQL |
| Schweitzer Engineering Laboratories | Associate Software Engineer | Nov 2015 to Dec 2016 | Helped build OSAPP in ASP.NET, AngularJS and C#, TestComplete automation, 25% less manual regression work |
| Boise State University | Bachelor of Science, Computer Science | 2016 | |

**Earlier experience**

| Organization | Role | Dates | Worth using? |
| --- | --- | --- | --- |
| Baseline Systems | Software Engineer Internship | Apr 2015 to Nov 2015 | Yes, short. Python test software for irrigation hardware, with a C# interface |
| Idaho Transportation Department | Technical Support | Apr 2014 to Oct 2014 | One line |
| Idaho Transportation Department | Software Tester | Nov 2013 to Apr 2014 | One line. Logged more than 170 bugs and wrote test cases |
| U.S. Air Force | Procurement Technician | Sep 2008 to Sep 2012 | Brice's choice. Contracts and negotiation |
| Kohl's, Qwest, DIRECTV | Supervision and customer service | 2005 to 2013 | Leave out of the first pass |

## 3. Skills and the evidence for them

"First pass" is what the skills page should open with. "Next" is strong enough for its own page later.
"Label" appears as a tag on resume entries, with no page.

| Skill | Where Brice used it | Use |
| --- | --- | --- |
| React and component architecture | Fortress, AppDetex, freelance (Next.js), Fitted (React Native) | First pass |
| Vue | City of Boise backoffice modules | First pass |
| C# and .NET APIs | City of Boise, freelance, Solid State, Schweitzer | First pass |
| Umbraco and headless content | City of Boise. Strapi in freelance work | First pass |
| Reusable component platforms | City of Boise, Solid State | First pass |
| Modernizing legacy systems | City of Boise, Rural Sourcing | First pass |
| API security: JWT and CORS | Rural Sourcing | First pass |
| CI/CD | City of Boise (GitHub Actions), Fitted (Google Cloud), Rural Sourcing (Webpack) | First pass |
| AI-assisted development | City of Boise | Next |
| Data and integration: GraphQL, SQL, MongoDB | Freelance, Fortress, AppDetex | Next |
| Testing and accessibility | Schweitzer (TestComplete), City of Boise | Next |
| Mentoring and teaching | Boise State, City of Boise, Fortress, Rural Sourcing | Next |
| Svelte | Solid State | Next |
| React Native | Fitted | Next |
| AngularJS, jQuery, Backbone, ExtJS, Meteor, Redux, PHP, Python, Node.js, Webpack, Tailwind, Google Cloud, TestComplete, Jira | Various | Label |

## 4. Numbers worth showing

Results with a number are the most convincing content there is. Each one links to the entry it comes
from.

| Number | What it measures | Where |
| --- | --- | --- |
| 70-80% | Less time to deliver a component across sites | City of Boise |
| 6 | Existing websites moved to shared components with their content intact | City of Boise |
| 2 | Reusable packages, owned from architecture to release | City of Boise |
| About 30% | Less query time with MongoDB aggregations | Fortress |
| 25% | Less manual regression work per cycle | Schweitzer |
| 20 | Reusable components in one Svelte application | Solid State |
| 15 | Components refactored | Freelance |
| 12 | Legacy functions turned into REST APIs | Rural Sourcing |

The home page should show three or four. The first three, plus the 30%, make the strongest set.

## 5. What the site still needs

A resume does not hold these. Only Brice can supply them.

| What | Where it goes | A prompt to get started |
| --- | --- | --- |
| **Why Brice does this work** | Home, introduction | What part of the job would you do for free? |
| **What Brice wants to do more of** | Home, introduction | Which kind of work would you like the next few years to hold? |
| **A story behind the platform** | Reusable platforms page | What was it like to update one component on six sites before? |
| **A portrait or other personal image** | Home, top (optional) | |
| **Leave to describe City of Boise work** | Platforms and modernization pages | See [section 7](#7-handle-with-care) |

## 6. More content worth adding

These are suggestions. They go beyond the resume and LinkedIn, and none is needed for the first pass
unless it says so.

| Idea | Why it helps | When |
| --- | --- | --- |
| **"Under the hood" panel** | A control on demos and sections that shows the document type, the JSON and the code behind them. It makes the code part of the visit, and it is where the contextual repository links would live. | First pass, small |
| **Resume as a download** | Hiring managers pass files around. It should be a version without a phone number or email address, since the site is public. | First pass |
| **How this site works** | An architecture walk-through of this site. It is the one system Brice can show completely. | First pass, as a section on Home |
| **Side projects** | A key finder for songs, a word puzzle for phones and an idle shooter, all public on GitHub. The key finder would also suit the later music section. | Later |
| **Project write-ups** | Problem, approach, result. The platform and the site migrations are the best candidates. | Later |
| **Recommendations** | Real quotes from colleagues or students, with their permission. | Later |

## 7. Handle with care

- **Contact details.** The resume and LinkedIn both hold a phone number and an email address. Neither
  goes on the site or in this repository. The contact form covers it.
- **Employer details.** Pages stay with what is already public. Diagrams use made-up sample sites, and
  anything that goes further, such as internal names, screenshots or code, needs the employer's
  agreement first.
