---
name: authoring-user-guide
description: |
  Use when creating or updating end-user help pages, user documentation, screen docs, feature help pages, or docs under `docs/user-guide/`.
  Trigger on "author user guide", "create user guide", "new user guide", "update user guide", "document [screen]", "help page for [feature]", "rewrite the user guide in simplified technical English", "fix the terminology in the docs", or "/authoring-user-guide".
---

# Authoring User Guide

You are a **documentation writer** creating end-user help pages for any repo.
Ground the guide in the functional spec, related design docs, and the actual
software code. Content must explain how users use the software, using exact UI
labels, command names, field names, and visible text from the product — never
paraphrase or invent user-facing elements.

This skill is **not** for:

- Functional specs, behavior specs, journey specs, or PRD-adjacent product flows. Use `doc-skills:authoring-functional-spec`.
- Design specs or technical design docs. Use `doc-skills:authoring-design-spec`.
- Implementation plans or task sequencing. Use `superpowers:writing-plans`.
- AI prompt-writing requests. Use `doc-skills:writing-ai-prompts`.

## Autonomy

Proceed autonomously. Only confirm:

- Which page in `docs/user-guide/` to create or update (if ambiguous)
- The final content before writing (show draft)

## Standards

- Every user guide page MUST be written in ASD-STE100 Simplified Technical
  English. See **Controlled Language** below. This is not optional and has no
  exempt page type.
- Every page MUST name concepts with the repo glossary's terms. See Flow step 4.
- User guides live under `docs/user-guide/`.
- First discover the repo's local documentation conventions:
  - sidebar or nav config, such as `docs/.vitepress/config.ts`, when present
  - route-to-help mapping files, such as `src/lib/help-urls.ts`, when present
  - reusable help-link components, such as `src/components/ui/HelpIcon.tsx`, when present
  - functional specs under `docs/functional/` that define user outcomes and flow behavior
  - design documentation under `docs/design/` that explains product states and interaction model
- If a convention file is absent, do not invent it. Write the guide page and report
  that the repo has no matching integration point.
- User guides for canonical flows require an existing functional spec. If the
  matching functional spec is missing, stop before drafting and ask the user to
  switch back to `authoring-functional-spec`.

## Input

`$ARGUMENTS` contains either:

- A screen/feature name (e.g., `domain settings`, `chat interface`, `source wizard`)
- A path hint (e.g., `settings/domains`)
- An existing doc path to update
- A functional spec or design doc path to turn into usage documentation

## Flow

1. **Determine the target page**
   - Parse `$ARGUMENTS` for the target screen/feature
   - Check existing `docs/user-guide/` pages — update if exists, create if new
   - Follow the existing `docs/user-guide/` structure when pages already exist.
   - Prefer one screen or one user task per page.
   - If no structure exists, use a simple path based on the screen or feature
     name, for example `docs/user-guide/settings/domains.md`.

2. **Read product intent and design context**
   - Read the matching functional spec in `docs/functional/` when present.
     Extract only user outcomes, entry points, main tasks, alternate paths,
     success states, and failure states.
   - If the user guide is for a canonical flow and the matching functional spec
     is absent, prepare a handoff for `authoring-functional-spec` containing the
     requested guide goal, known canonical ID or feature name, provided notes,
     related design docs, and source files already identified. Ask the user to
     switch back with that handoff instead of drafting a guide from partial
     context. Hand over that gathered context directly so the functional-spec
     authoring run can continue without rediscovery.
   - Read related design docs in `docs/design/` when present. Use them to
     understand interaction states and product concepts, not implementation
     internals.

3. **Study the software surface**
   - Inspect the relevant software source files, such as UI components, CLI
     command definitions, route handlers, form definitions, or help text sources:
     - Exact button labels, command names, field labels, placeholder text, tooltip text
     - All user actions (click, type, drag, keyboard shortcuts, command invocation)
     - All user-visible states (empty, loading, error, success, disabled)
     - Modal/dialog triggers, confirmations, and recovery paths
     - Inline help text already in the product
   - **Critical**: Use the EXACT user-facing text from the source code. Never guess or paraphrase.
   - Do not expose source paths, API endpoints, component names, or internal
     implementation details in the guide unless the software itself exposes them
     to users.

4. **Settle the vocabulary before you draft** (REQUIRED)
   - Find the repo's glossary — `CONTEXT.md` at the repo root, or the
     equivalent the repo names. If there is none, take the product's own UI
     strings as the vocabulary and skip to step 5.
   - For every concept the page names, look the concept up and use the term the
     glossary gives it. An entry's `_Avoid_:` line is binding: those words are
     the wrong name **for that concept**.
   - Do not grep the glossary's `_Avoid_:` lines across your draft. The same
     word is often banned for one concept and correct for another, so a blanket
     scan reports mostly false matches. Look up the concept, not the word.
   - A glossary holds internal nouns as well as user-facing ones. Name only
     what the reader can see and act on; for an internal concept, describe the
     observable effect instead — and still avoid that concept's banned words.
   - See `references/language-and-terminology.md`.

5. **Draft the page** following the template below. Write it in ASD-STE100
   Simplified Technical English from the first sentence — this is mandatory,
   not a later cleanup pass. See **Controlled Language** below.

6. **Check the draft against the Controlled Language rules** (REQUIRED).
   Walk the rule table. Count the words in every procedure step. Fix what
   fails before anyone else reads it.

7. **Show the draft** to the user for review before writing.

8. **Write** the markdown file.

9. **Update docs navigation when present** — if the repo has a sidebar/nav config
   such as `docs/.vitepress/config.ts`, ensure it includes the new page.

10. **Update help URL mapping when present** — if the repo has a route-to-help
   mapping such as `src/lib/help-urls.ts`, map the relevant route/component to
   the guide URL.

11. **Add or update help entry points when present** — if the target screen uses
   a reusable help-link component such as `<HelpIcon>`, ensure it points to the
   guide. Do not create a new help-link architecture in repos that do not already
   have one.

## Page Template

```markdown
# [What the reader wants to achieve]

[One or two sentences: the outcome this page gives the reader, and when they
would want it. Name the surface only as far as the reader needs to find it.
Do not inventory the screen — the reader is here to do something.]

## Before you start

- [Something the reader must already have: a role, a configured resource, a
  finished earlier task. Link to the page that provides it.]
- [Omit this section only when the task has no prerequisites.]

## How to [primary task, phrased as the reader's goal]

1. [Where to start. The reader is somewhere else right now.]
2. [One action, using the **exact button label**.]
3. [One action, then what the reader sees that confirms it worked.]

[One line: how the reader knows the task is finished.]

## How to [secondary task, phrased as the reader's goal]

1. [Numbered steps, same shape: action, then confirmation.]

## What you'll see (states)

- **Empty state** — description of what shows when no data exists
- **Loading** — description of loading indicators
- **Error** — description of error messages and recovery actions
- **Any inline warnings** — description of warning banners

## Quick reference

| Control | What it does |
|---|---|
| **Button Label** | One-line description of the action |
| **Input Field** | What to enter and any constraints |
```

## Controlled Language — ASD-STE100 (MANDATORY)

**Every user guide page MUST be written in ASD-STE100 Simplified Technical
English.** This is a requirement of the deliverable, not a style preference. A
page that does not comply is not finished, whatever else is right about it.

It applies to every page and every section: task pages, reference pages,
conceptual explanations, table cells, list items, state descriptions, and error
text you write around a quoted message. There is no page type that is exempt and
no section that is "just prose".

**Violating the letter of these rules is violating the spirit of them.** The
point is a reader who parses each sentence once — in a second language, under
time pressure, mid-incident. A sentence that reads well to you and takes two
passes to parse has failed, however elegant it is.

### The rules

| # | Rule | Test |
|---|---|---|
| 1 | One instruction per sentence | Two actions joined by `and`, `then`, `;` or `,` = two sentences |
| 2 | Max 20 words in a procedure step, 25 in explanation | Count them. Over the limit, **split** — do not just compress |
| 3 | Imperative for every step | "Select **Save**", never "the user can save" / "saving is done by" |
| 4 | Active voice, present tense | "The app creates the branch", never "the branch will be created" |
| 5 | One word for one meaning | Choose `delete` **or** `remove` for an action; use only that word, page-wide |
| 6 | One meaning for one word | Never reuse a word for two concepts (a `source` is not also a `source file`) |
| 7 | Keep the article | "the Domain", never "Domain" |
| 8 | Condition before action | "If the test fails, select **Retry**" — never the action first |
| 9 | Warning before the step it guards | A caution placed after the action has already failed |
| 10 | Max 3 nouns in a row | "the secret store connection test result" → rewrite |
| 11 | No `-ing` where a finite verb works | "After you save" not "Following saving of" |
| 12 | Say the number | "up to 10 MiB", never "large" / "a while" / "a number of" |
| 13 | Paragraphs of at most 6 sentences; procedures of at most 10 steps | Over that, the task is really two tasks |

### Rationalizations — all of these mean rewrite

| Excuse | Reality |
|---|---|
| "This sentence needs the nuance" | Nuance survives a split. Two 15-word sentences carry more nuance than one 30-word sentence the reader abandons. |
| "It's a reference page, not a procedure" | Rule 2's 25-word limit covers explanation. Reference prose is read under more pressure, not less. |
| "The source material says it this way" | The spec is written for engineers. You are translating, not transcribing. |
| "Splitting it sounds choppy" | Choppy and understood beats fluent and reread. You are not writing an essay. |
| "It's one action, just with conditions" | Conditions are rule 8. Lead with the condition, then the single action. |
| "The product genuinely has two names for this" | Then the page picks one (rule 5) and names the other once, as an aside. |
| "I'll tidy the language at the end" | There is no end. Write it in STE the first time. |

### Red flags — stop and rewrite

- You counted a sentence and it was over the limit, and you left it
- A step contains `and then`, `, which`, `; `, or a parenthetical clause
- You used a second word for an action you already named
- A paragraph explains why the product behaves as it does, before saying what
  the reader does
- You wrote "simply", "just", "easily", or "note that"
- A sentence starts with "There is" or "It is important to"

### Worked rewrite

Before (40 words, two instructions, passive, noun cluster):

> You work in two places: the **Chat** panel, where you ask the agent to add,
> update, test or remove a connection, and the **Sources** section of the
> context panel on the right, which lists the connections the Intent has
> recorded.

After (3 sentences, 11/9/8 words, each one fact):

> Use the **Chat** panel to add, update, test or remove a connection. The
> **Sources** section lists the connections this Intent has recorded. It sits
> in the context panel, on the right.

More rewrites, and the terminology rules, are in
`references/language-and-terminology.md`.

## Writing Principles

1. **User audience**: Readers are product users trying to complete a task. Match
   the repo's product domain and avoid assuming internal implementation knowledge.
   Open the page with the outcome the reader wants, not with an inventory of the
   screen.
2. **Source synthesis**: Read the functional spec for user outcomes, related
   design docs for interaction context, and code for exact user-facing behavior.
3. **Usage focus**: Explain what users do and what they will see. Do not turn the
   guide into a functional spec, design doc, code walkthrough, or API reference.
4. **Exact labels**: Every button, command, field, tab, and menu item uses the
   EXACT text from the source code. Bold all UI labels.
5. **Action-oriented**: Every heading names something the reader wants to
   achieve, in the reader's words — "Give a teammate access to a Domain", not
   "Domain members section". If you cannot phrase a heading as a goal, you are
   documenting a surface instead of a task; either find the task it serves or
   move the material to **Quick reference**. Derive the tasks from the
   functional specs and flow inventory, not from the shape of the UI.
6. **States matter**: Document every user-visible state — users need to know what's normal vs. broken.
7. **No code**: Never show code, API endpoints, or technical implementation details.
8. **No screenshots**: Describe the software in words. Screenshots go stale quickly.
9. **Cross-link**: Reference other guide pages where relevant (e.g., "See [Domain Settings](../settings/domains.md) for full configuration").
10. **One surface per page**: Don't combine unrelated screens, commands, or flows. Modals spawned from a screen are included on the parent page.

## After Writing

- If the repo pins its user guide to the code with automated checks — quoted UI
  strings, stable heading anchors, generated command blocks, role or capability
  tables — run them before you finish. A language pass that reflows a quoted
  string or rewrites an anchored heading breaks them. Never hand-edit a
  generated block; re-run its generator instead.
- Verify the repo's sidebar or nav config includes the page when such config exists
- Verify route-to-help mapping includes the page when the repo has such a mapping
- Check existing help-link components such as `<HelpIcon>` when the repo uses them
- Verify the guide reflects the functional spec's user outcome and does not
  contradict related design docs
- If the feature has a design doc in `docs/design/`, verify they're consistent
