# Docs

Planning documents for the site. They say what the site contains and how that content is structured,
and the code follows from them.

Up: [project README](../README.md). The order of work is in the [Master Plan](../MASTER_PLAN.md).

| Document | What it answers | Phase |
| --- | --- | --- |
| [Content analysis](content-analysis.md) | What do Brice's resume and LinkedIn give us, and what is missing? | [1](../MASTER_PLAN.md#phase-1-content-analysis) |
| [Content roadmap](content-roadmap.md) | What is on each page, and in what order do we build it? | [3](../MASTER_PLAN.md#phase-3-content-roadmap) |
| [Data structure map](data-structure-map.md) | Which document types and data types does Umbraco need? | [2, then every later phase](../MASTER_PLAN.md#phase-2-data-structure-map) |

**Where to start:** read the content roadmap first. When it names a type such as `resumeEntry`, look
it up in the data structure map. The content analysis is the evidence behind both.

**When you change one of these:** a new type goes in the map in the same pull request as the roadmap
that needs it.

Still to come: the front end roadmap (phase 4) and the server API roadmap (phase 5).
