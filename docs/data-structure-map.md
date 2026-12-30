# Data structure map

The document types and data types to create in Umbraco 17, sorted into buckets. This is the plan
for the content model. Nothing here exists in Umbraco yet.

Up: [docs](README.md). Related: [content roadmap](content-roadmap.md), which says what content goes
into each type.

**Status:** first version, built up while writing the content roadmap. The front end and API roadmaps
add to it. Types marked *provisional* wait for a decision.

**Contents**

1. [How the content fits together](#1-how-the-content-fits-together)
2. [Buckets](#2-buckets)
3. [Conventions](#3-conventions)
4. [Document types](#4-document-types)
5. [Element types](#5-element-types)
6. [Data types](#6-data-types)
7. [Umbraco facts behind the map](#7-umbraco-facts-behind-the-map)

## 1. How the content fits together

Two nodes sit at the root. `homePage` holds everything with an address, and `dataFolder` holds
everything that is reused or configures the site.

```mermaid
flowchart TB
  subgraph pages["Pages"]
    home["homePage"] --> content["contentPage"]
    home --> skills["skillsPage"] --> skillpage["skillPage"]
  end
  subgraph data["Data"]
    folder["dataFolder"] --> settings["siteSettings"]
    folder --> entry["resumeEntry"]
    folder --> skill["skill"]
    folder --> link["externalLink"]
    folder -. provisional .-> theme["theme"]
  end
  skillpage -- "is about" --> skill
  entry -- "used" --> skill
  settings -- "repository link" --> link
```

Every page is built the same way. It has a list of sections, and a section can hold smaller items.

```mermaid
flowchart LR
  page["Any page"] -- "sections" --> section["A section<br/>such as demoSection"]
  section -- "holds" --> item["An item<br/>such as demo"]
  section -. "settings" .-> settings["sectionSettings"]
  section -- "picks" --> data["Data<br/>such as resumeEntry"]
```

## 2. Buckets

```text
{
  doctypes: {
    compositions: [
      pageComposition, sectionsComposition, seoComposition
    ],
    pages: [
      homePage, contentPage, skillsPage, skillPage
    ],
    settings: [
      siteSettings
    ],
    data: [
      resumeEntry, skill, externalLink, theme
    ],
    folders: [
      dataFolder
    ],
    elements: {
      compositions: [
        sectionHeaderElement, repoReferenceElement
      ],
      sections: [
        heroSection, richTextSection, cardGridSection, statsSection,
        demoSection, diagramSection, codeSampleSection, siteExampleSection,
        resumeEntriesSection, skillListSection, externalLinksSection,
        apiExplorerSection, contactFormSection, signInSection,
        callToActionSection
      ],
      items: [
        audienceOption, evidencePhrase, card, stat, demo, diagramStep,
        codeSample, endpointGroup, endpointReference, navItem
      ],
      siteParts: [
        siteHeader, siteFooter, themeVariant
      ],
      blockSettings: [
        sectionSettings
      ],
    },
    templates: []
  },
  datatypes: {
    primitive: [
      "Textstring",
      "Textarea",
      "True/false",
      "Date Only - Day",
      "Repeatable Textstrings - Lines",
      "Code Editor - JSON",
      "Code Editor - Source",
    ],
    richText: [
      "Rich Text - Body",
    ],
    choices: [
      "Dropdown - Skill Category",
      "Dropdown - Resume Entry Kind",
      "Dropdown - Entry Layout",
      "Dropdown - Link Kind",
      "Dropdown - Demo",
      "Dropdown - Code Language",
      "Dropdown - Section Tone",
      "Checkbox List - Link Placements",
    ],
    pickers: [
      "Image Media Picker",
      "Multi URL Picker",
      "Multi URL Picker - Single Link",
      "Content Picker - Page",
      "Content Picker - Skill",
      "Content Picker - Skills",
      "Content Picker - Resume Entries",
      "Content Picker - External Link",
      "Content Picker - External Links",
      "Content Picker - Theme",
      "Eye Dropper - Color",
    ],
    blockList: [
      "Block List - Page Sections",
      "Block List - Audience Options",
      "Block List - Cards",
      "Block List - Stats",
      "Block List - Diagram Steps",
      "Block List - Code Samples",
      "Block List - Endpoint Groups",
      "Block List - Endpoints",
      "Block List - Navigation Items",
    ],
    singleBlock: [
      "Single Block - Demo",
      "Single Block - Site Header",
      "Single Block - Site Footer",
      "Single Block - Theme Variant",
    ],
    listViews: []
  }
}
```

## 3. Conventions

- **Aliases are camelCase**, and they are what the front end sees in the API. Changing one later
  breaks the front ends, so agree on them here first.
- **Suffixes say what a type is:** `Page`, `Section`, `Composition`, `Element` (a composition for
  elements).
- **Page compositions and element compositions are kept apart**, so neither gains properties meant for
  the other.
- **Data types are reused unless the configuration has to differ.** Built-in ones are used as they
  come.
- **Settings never name a color or a size.** They name a role, such as "Subtle", and the theme decides
  what it looks like.
- **Anything used in two places is data.** A job is written once as a `resumeEntry` and shown on the
  resume, the home page and the skill pages.

## 4. Document types

### Compositions

Groups of properties shared by pages. They are never created as content.

#### `pageComposition`

**Page.** What every page has.

| Property | Data type | Notes |
| --- | --- | --- |
| `pageTitle` | Textstring | The visible title of the page |
| `pageIntro` | Textarea | One or two sentences under the title, also used in lists of pages |
| `repoPath` | Textstring | Folder in this repository that builds the page. Unused until contextual links are added |

#### `sectionsComposition`

**Sections.** Lets a page be built from sections.

| Property | Data type | Notes |
| --- | --- | --- |
| `sections` | Block List - Page Sections |  |

#### `seoComposition`

**Search and sharing.** What search engines and shared links show.

| Property | Data type | Notes |
| --- | --- | --- |
| `metaTitle` | Textstring | Falls back to `pageTitle` |
| `metaDescription` | Textarea | Falls back to `pageIntro` |
| `shareImage` | Image Media Picker | Falls back to `defaultShareImage` in `siteSettings` |
| `hideFromSearch` | True/false | For the sign-in, signed-in and not-found pages |

### Pages

Content with an address on the site.

#### `homePage`

**Home.** The root of the site and the page at `/`.

Uses `pageComposition`, `sectionsComposition`, `seoComposition`. Allowed at root. Children: `contentPage`, `skillsPage`.

No properties of its own.

#### `contentPage`

**Content page.** Any page that needs nothing beyond its sections. API, Resume, Contact, Sign in, Signed-in area and Not found all use it.

Uses `pageComposition`, `sectionsComposition`, `seoComposition`. Children: `contentPage`.

No properties of its own.

#### `skillsPage`

**Skills.** The skills overview. Its child pages, in tree order, are its table of contents.

Uses `pageComposition`, `sectionsComposition`, `seoComposition`. Children: `skillPage`.

No properties of its own.

#### `skillPage`

**Skill page.** One skill in depth.

Uses `pageComposition`, `sectionsComposition`, `seoComposition`.

| Property | Data type | Notes |
| --- | --- | --- |
| `skill` | Content Picker - Skill | The skill this page is about. Supplies the category and links it to resume entries |

### Settings

Configuration for the whole site.

#### `siteSettings`

**Site settings.** Site-wide configuration. One node.

| Property | Data type | Notes |
| --- | --- | --- |
| `siteName` | Textstring |  |
| `siteTagline` | Textstring |  |
| `siteLogo` | Image Media Picker |  |
| `repositoryLink` | Content Picker - External Link | The link to this repository on every page |
| `header` | Single Block - Site Header |  |
| `footer` | Single Block - Site Footer |  |
| `notFoundPage` | Content Picker - Page |  |
| `signInPage` | Content Picker - Page |  |
| `defaultShareImage` | Image Media Picker |  |
| `defaultTheme` | Content Picker - Theme | Provisional, with `theme` |

### Data

Content that has no page of its own and is reused in several places.

#### `resumeEntry`

**Resume entry.** One job, teaching role or degree. Used by the resume, the home page timeline and the skill pages, so it is written once.

| Property | Data type | Notes |
| --- | --- | --- |
| `entryKind` | Dropdown - Resume Entry Kind |  |
| `organization` | Textstring |  |
| `roleTitle` | Textstring | Job title, or the degree for education |
| `startDate` | Date Only - Day | Empty when only the end is known, as for the degree |
| `endDate` | Date Only - Day | Empty means present |
| `location` | Textstring |  |
| `summary` | Textarea | One sentence, shown in the timeline |
| `highlights` | Repeatable Textstrings - Lines | The bullet points |
| `skills` | Content Picker - Skills |  |
| `organizationLink` | Multi URL Picker - Single Link |  |

#### `skill`

**Skill.** A skill as a label. Many skills have no page of their own, such as Webpack, so this is separate from `skillPage`.

| Property | Data type | Notes |
| --- | --- | --- |
| `skillName` | Textstring |  |
| `skillCategory` | Dropdown - Skill Category |  |
| `usedOnThisSite` | True/false | Shows the "used on this site" mark |

#### `externalLink`

**External link.** A link to somewhere else that appears in more than one place: this repository, GitHub, LinkedIn.

| Property | Data type | Notes |
| --- | --- | --- |
| `linkLabel` | Textstring |  |
| `linkTarget` | Multi URL Picker - Single Link |  |
| `linkKind` | Dropdown - Link Kind |  |
| `placements` | Checkbox List - Link Placements | Where it shows without being picked by hand |

#### `theme` (provisional)

**Theme.** A theme with its light and dark variants. Only needed if themes become content.

| Property | Data type | Notes |
| --- | --- | --- |
| `themeKey` | Textstring | The value the front end puts on the page |
| `lightVariant` | Single Block - Theme Variant |  |
| `darkVariant` | Single Block - Theme Variant |  |

### Folders

Structure for the content tree.

#### `dataFolder`

**Data folder.** Holds everything that is not a page. Can be nested to group entries.

Allowed at root. Children: `dataFolder`, `siteSettings`, `resumeEntry`, `skill`, `externalLink`, `theme`.

No properties of its own.

### Templates

Empty on purpose. Templates render HTML on the server, and here every front end does its own rendering. Document types are created without one.

## 5. Element types

Element types are the building blocks inside pages. They only exist inside a block editor.

### Element compositions

Groups of properties shared by elements.

#### `sectionHeaderElement`

**Section header.** The heading block most sections start with.

| Property | Data type | Notes |
| --- | --- | --- |
| `eyebrow` | Textstring | Short label above the heading. Optional |
| `heading` | Textstring |  |
| `sectionIntro` | Textarea | Optional |

#### `repoReferenceElement`

**Repository reference.** Points a block at the code behind it.

| Property | Data type | Notes |
| --- | --- | --- |
| `repoPath` | Textstring | File or folder in this repository |

### Sections

The blocks a page is built from.

#### `heroSection`

**Hero.** The opening of the home page.

| Property | Data type | Notes |
| --- | --- | --- |
| `headline` | Textstring |  |
| `subheadline` | Textarea | Default text, before a visitor picks an option |
| `portrait` | Image Media Picker | Optional |
| `actions` | Multi URL Picker |  |
| `audienceOptions` | Block List - Audience Options |  |

#### `richTextSection`

**Rich text.** Any run of text.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `body` | Rich Text - Body |  |

#### `cardGridSection`

**Card grid.** A small set of related points.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `cards` | Block List - Cards |  |

#### `statsSection`

**Numbers.** A row of results.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `stats` | Block List - Stats |  |

#### `demoSection`

**Demo.** A full-width interactive demo.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `demo` | Single Block - Demo |  |

#### `diagramSection`

**Diagram.** An architecture map or infographic that visitors can step through.

Uses `sectionHeaderElement`, `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `diagramLight` | Image Media Picker | For light variants |
| `diagramDark` | Image Media Picker | For dark variants |
| `textAlternative` | Textarea | The same information in words |
| `steps` | Block List - Diagram Steps |  |

#### `codeSampleSection`

**Code samples.** One or more samples, shown side by side or in tabs.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `samples` | Block List - Code Samples |  |

#### `siteExampleSection`

**Used on this site.** Points to a part of this site that uses the skill.

Uses `sectionHeaderElement`, `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `exampleText` | Textarea |  |
| `examplePage` | Content Picker - Page |  |

#### `resumeEntriesSection`

**Resume entries.** A list of `resumeEntry` items. With nothing picked, it finds them by kind and skill.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `entryKind` | Dropdown - Resume Entry Kind | Optional filter |
| `filterSkill` | Content Picker - Skill | Optional filter |
| `entries` | Content Picker - Resume Entries | Optional. Picking entries overrides the filters |
| `entryLayout` | Dropdown - Entry Layout |  |

#### `skillListSection`

**Skill list.** Skills grouped by category, linked where a skill has a page.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `skills` | Content Picker - Skills | Optional. Empty means all |

#### `externalLinksSection`

**External links.** A list of `externalLink` items.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `links` | Content Picker - External Links | Optional. Empty means every link placed on Contact |

#### `apiExplorerSection`

**API explorer.** The list of endpoints with the request form and the response.

Uses `sectionHeaderElement`, `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `endpointGroups` | Block List - Endpoint Groups |  |

#### `contactFormSection`

**Contact form.** The form that reaches Brice.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `reasons` | Repeatable Textstrings - Lines | Choices for "What is this about?" |
| `submitLabel` | Textstring |  |
| `successMessage` | Textarea |  |
| `errorMessage` | Textarea |  |
| `privacyNote` | Textarea | What happens to the message |

#### `signInSection`

**Sign in.** The two steps of signing in with a one-time code.

Uses `sectionHeaderElement`, `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `requestText` | Textarea | Shown with the address field |
| `codeText` | Textarea | Shown with the code field |
| `privacyNote` | Textarea | What is kept, and for how long |
| `successPage` | Content Picker - Page |  |

#### `callToActionSection`

**Call to action.** The closing prompt on a page.

Uses `sectionHeaderElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `actionText` | Textarea |  |
| `actions` | Multi URL Picker |  |

### Items

Smaller blocks used inside sections.

#### `audienceOption`

**Audience option.** One answer to "what brings you here?"

| Property | Data type | Notes |
| --- | --- | --- |
| `optionLabel` | Textstring |  |
| `optionMessage` | Textarea | Replaces the subheadline |
| `optionActions` | Multi URL Picker | Replaces the hero actions |

#### `evidencePhrase`

**Evidence phrase.** A phrase inside running text that opens the facts behind it. Used inline in rich text.

| Property | Data type | Notes |
| --- | --- | --- |
| `phrase` | Textstring |  |
| `evidenceText` | Textarea |  |
| `evidenceLink` | Multi URL Picker - Single Link | Optional |

#### `card`

**Card.** One point in a card grid.

| Property | Data type | Notes |
| --- | --- | --- |
| `cardTitle` | Textstring |  |
| `cardText` | Textarea |  |
| `cardLink` | Multi URL Picker - Single Link | Optional |
| `cardDemo` | Single Block - Demo | Optional |

#### `stat`

**Number.** One result and what it means.

| Property | Data type | Notes |
| --- | --- | --- |
| `statValue` | Textstring | Text, so that "70-80%" and "about 30%" both fit |
| `statLabel` | Textstring |  |
| `statSource` | Content Picker - Resume Entries | The entry the number comes from |

#### `demo`

**Demo.** Connects a place in the content to a demo in the front end. The demo is code. Its words and starting data are content.

Uses `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `demoKey` | Dropdown - Demo |  |
| `demoInstructions` | Textarea | What to try |
| `demoData` | Code Editor - JSON | Starting data. Optional |
| `demoTextAlternative` | Textarea | What the demo shows, for anyone who cannot use it |

#### `diagramStep`

**Diagram step.** One step in walking through a diagram.

| Property | Data type | Notes |
| --- | --- | --- |
| `stepTitle` | Textstring |  |
| `stepText` | Textarea |  |

#### `codeSample`

**Code sample.** A piece of code with its name.

Uses `repoReferenceElement`.

| Property | Data type | Notes |
| --- | --- | --- |
| `sampleLabel` | Textstring | For example "React" or "Before" |
| `codeLanguage` | Dropdown - Code Language |  |
| `code` | Code Editor - Source |  |

#### `endpointGroup`

**Endpoint group.** Endpoints that belong together.

| Property | Data type | Notes |
| --- | --- | --- |
| `groupTitle` | Textstring |  |
| `groupText` | Textarea |  |
| `endpoints` | Block List - Endpoints |  |

#### `endpointReference`

**Endpoint reference.** Adds plain-language help to an endpoint. The path, method and contract come from the server, not from here.

| Property | Data type | Notes |
| --- | --- | --- |
| `operationId` | Textstring | Matches the operation in the OpenAPI document |
| `endpointText` | Textarea |  |
| `sampleBody` | Code Editor - JSON | Optional starting body |

#### `navItem`

**Navigation item.** One link in the header or footer.

| Property | Data type | Notes |
| --- | --- | --- |
| `navLink` | Multi URL Picker - Single Link |  |

### Site parts

Blocks used by the site settings and themes.

#### `siteHeader`

**Site header.** The header on every page.

| Property | Data type | Notes |
| --- | --- | --- |
| `headerItems` | Block List - Navigation Items |  |
| `showThemeSwitcher` | True/false |  |
| `showSignIn` | True/false |  |

#### `siteFooter`

**Site footer.** The footer on every page.

| Property | Data type | Notes |
| --- | --- | --- |
| `footerText` | Textarea |  |
| `footerItems` | Block List - Navigation Items |  |
| `copyrightName` | Textstring | The year is added by the front end |

#### `themeVariant` (provisional)

**Theme variant.** The colors for one variant. The list is a placeholder until the design language is chosen.

| Property | Data type | Notes |
| --- | --- | --- |
| `background` | Eye Dropper - Color |  |
| `surface` | Eye Dropper - Color |  |
| `text` | Eye Dropper - Color |  |
| `mutedText` | Eye Dropper - Color |  |
| `primary` | Eye Dropper - Color |  |
| `accent` | Eye Dropper - Color |  |
| `border` | Eye Dropper - Color |  |

### Block settings

The settings side of a block.

#### `sectionSettings`

**Section settings.** Settings every section shares.

| Property | Data type | Notes |
| --- | --- | --- |
| `anchorId` | Textstring | For links to a section |
| `sectionTone` | Dropdown - Section Tone |  |
| `hideSection` | True/false | Keeps a section in the backoffice without showing it |

## 6. Data types

Umbraco identifies a data type by its name and key. It has no alias, so the map uses names. Custom ones are named "Editor - Purpose".

### Primitive

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Textstring | `Umbraco.TextBox` | One line of text | Built in |
| Textarea | `Umbraco.TextArea` | Several lines of plain text | Built in |
| True/false | `Umbraco.TrueFalse` | On or off | Built in |
| Date Only - Day | `Umbraco.DateOnly` | A date with no time. For month-only dates, use the first of the month | New |
| Repeatable Textstrings - Lines | `Umbraco.MultipleTextString` | A list of single lines, in order | New |
| Code Editor - JSON | `Umbraco.Plain.String` | Code editor set to JSON | New |
| Code Editor - Source | `Umbraco.Plain.String` | Code editor for source samples | New |

### Rich text

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Rich Text - Body | `Umbraco.RichText` | Headings 2 to 4, lists, links, quotes and code. Allows `evidencePhrase` as an inline block | New |

### Choices

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Dropdown - Skill Category | `Umbraco.DropDown.Flexible` | Front end; Back end and integration; Architecture and delivery; People and teaching | New |
| Dropdown - Resume Entry Kind | `Umbraco.DropDown.Flexible` | Work; Teaching; Education; Earlier experience | New |
| Dropdown - Entry Layout | `Umbraco.DropDown.Flexible` | Timeline; Detailed | New |
| Dropdown - Link Kind | `Umbraco.DropDown.Flexible` | Repository; Code profile; Professional profile; Reference. The front end picks the icon from it | New |
| Dropdown - Demo | `Umbraco.DropDown.Flexible` | The keys of the demos the front end has registered. See the [demo list](content-roadmap.md#8-interactive-demos) | New |
| Dropdown - Code Language | `Umbraco.DropDown.Flexible` | tsx; ts; vue; csharp; json; yaml; sql; html | New |
| Dropdown - Section Tone | `Umbraco.DropDown.Flexible` | Default; Subtle; Strong. Names a role in the theme, never a color | New |
| Checkbox List - Link Placements | `Umbraco.CheckBoxList` | Header; Footer; Contact | New |

### Pickers

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Image Media Picker | `Umbraco.MediaPicker3` | One image | Built in |
| Multi URL Picker | `Umbraco.MultiUrlPicker` | Any number of internal, external or media links | Built in |
| Multi URL Picker - Single Link | `Umbraco.MultiUrlPicker` | Exactly one link | New |
| Content Picker - Page | `Umbraco.MultiNodeTreePicker` | One page: `contentPage`, `skillsPage`, `skillPage` or `homePage` | New |
| Content Picker - Skill | `Umbraco.MultiNodeTreePicker` | One `skill` | New |
| Content Picker - Skills | `Umbraco.MultiNodeTreePicker` | Any number of `skill` | New |
| Content Picker - Resume Entries | `Umbraco.MultiNodeTreePicker` | Any number of `resumeEntry` | New |
| Content Picker - External Link | `Umbraco.MultiNodeTreePicker` | One `externalLink` | New |
| Content Picker - External Links | `Umbraco.MultiNodeTreePicker` | Any number of `externalLink` | New |
| Content Picker - Theme (provisional) | `Umbraco.MultiNodeTreePicker` | One `theme` | New |
| Eye Dropper - Color (provisional) | `Umbraco.ColorPicker.EyeDropper` | One color value | New |

### Block lists

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Block List - Page Sections | `Umbraco.BlockList` | Allows every element in the [sections](#sections) bucket. Settings model: `sectionSettings` | New |
| Block List - Audience Options | `Umbraco.BlockList` | Allows `audienceOption` | New |
| Block List - Cards | `Umbraco.BlockList` | Allows `card` | New |
| Block List - Stats | `Umbraco.BlockList` | Allows `stat` | New |
| Block List - Diagram Steps | `Umbraco.BlockList` | Allows `diagramStep` | New |
| Block List - Code Samples | `Umbraco.BlockList` | Allows `codeSample` | New |
| Block List - Endpoint Groups | `Umbraco.BlockList` | Allows `endpointGroup` | New |
| Block List - Endpoints | `Umbraco.BlockList` | Allows `endpointReference` | New |
| Block List - Navigation Items | `Umbraco.BlockList` | Allows `navItem` | New |

### Single blocks

| Name | Editor | Configuration | Origin |
| --- | --- | --- | --- |
| Single Block - Demo | `Umbraco.SingleBlock` | Allows `demo` | New |
| Single Block - Site Header | `Umbraco.SingleBlock` | Allows `siteHeader` | New |
| Single Block - Site Footer | `Umbraco.SingleBlock` | Allows `siteFooter` | New |
| Single Block - Theme Variant (provisional) | `Umbraco.SingleBlock` | Allows `themeVariant` | New |

### List views

Empty for now. The built-in "List View - Content" can turn a folder into a sortable list. That starts to pay off when a folder holds more entries than fit comfortably in the tree.

## 7. Umbraco facts behind the map

Checked against the Umbraco 17 documentation on December 29, 2026.

- **Nothing special is needed at the root.** Any document type can be a root once "Allow at root" is
  switched on for it. That makes the "Home" and "Data Folder" roots from the Master Plan a good fit.
  [Document types](https://docs.umbraco.com/umbraco-cms/17.latest/develop-with-umbraco/tutorials/creating-a-basic-website/document-types)
- **Templates are optional.** Umbraco offers "Document Type" and "Document Type with Template" as
  separate choices.
  [Document type options](https://docs.umbraco.com/umbraco-cms/17.latest/model-your-content/content-types-and-structure/data/defining-content/document-type-options)
- **Blocks need element types.** Each block has a required content model and an optional settings
  model. Block List's "single block mode" is deprecated in favor of the Single Block editor, so the
  map uses Single Block.
  [Block List](https://docs.umbraco.com/umbraco-cms/17.latest/model-your-content/property-editors/built-in-umbraco-property-editors/block-editor/block-list-editor)
- **Rich text can hold inline blocks**, which is what makes `evidencePhrase` possible.
  [Rich text blocks](https://docs.umbraco.com/umbraco-cms/17.latest/model-your-content/property-editors/built-in-umbraco-property-editors/rich-text-editor/blocks)
- **"Content Picker" can be limited to certain types and to a number of items.** In version 17 the
  editor with that name stores its value as `Umbraco.MultiNodeTreePicker`, so that is the editor
  listed in the map.
  [Content Picker](https://docs.umbraco.com/umbraco-cms/17.latest/model-your-content/property-editors/built-in-umbraco-property-editors/content-picker),
  [property editor UIs](https://docs.umbraco.com/umbraco-cms/17.latest/reference/property-editor-uis)
- **Picked content arrives empty by default.** The Delivery API returns a reference, and the front end
  asks for its properties with `expand`. The content of blocks is always included.
  [Expansion and limiting](https://docs.umbraco.com/umbraco-cms/17.latest/develop-with-umbraco/headless-and-apis/content-delivery-api/property-expansion-and-limiting)
