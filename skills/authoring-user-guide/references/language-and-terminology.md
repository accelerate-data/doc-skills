# Language and Terminology Reference

Supporting reference for `authoring-user-guide`. The SKILL.md carries the rules;
this file carries the detail, the judgment calls, and the worked examples.

Two separate obligations:

- **Controlled language** — ASD-STE100 Simplified Technical English. How a
  sentence is built. Mandatory for every page.
- **Terminology** — which word names a concept. Taken from the repo's glossary.

A page can satisfy one and fail the other. Check both.

## Part 1 — ASD-STE100 Simplified Technical English

ASD-STE100 is the controlled-English standard written for aerospace maintenance
documentation, where a misread instruction is expensive and most readers work in
a second language. Both conditions hold for product documentation.

The standard has two halves: writing rules, and a dictionary of approved words.
This skill adopts the writing rules in full and replaces the aerospace dictionary
with the repo's own glossary (Part 2) plus the product's UI strings.

### Sentence construction

**One instruction per sentence.** This is the rule that does the most work and
the one most often negotiated away.

> ✗ Tell the agent the secrets exist and it tests the connection the same way a
> pipeline run will, then commits and pushes the connection to the branch.

> ✓ Tell the agent that the secrets exist. The agent tests the connection the
> same way a pipeline run does. It then commits the connection and pushes it.

**Length limits.** 20 words for a procedure step, 25 for explanation. Count
them. The limit is a detector, not a target — a 19-word sentence carrying three
clauses still fails the one-instruction rule.

Over the limit, split on the joint. Do not compress by deleting the words that
carry the meaning:

> ✗ Before you save a different type, an inline notice states that Vibedata does
> not copy secret values to the new store, that every Intent inherits the binding
> as soon as it is saved, and that any session already running against the old
> configuration must restart. *(55 words, three facts)*

> ✓ A notice appears before you save a different type. It states three things.
> Vibedata does not copy secret values to the new store. Every Intent inherits
> the new binding as soon as you save. Work already running against the old
> configuration must restart. *(5 sentences, max 14 words)*

**Imperative for instructions.** The reader is being told what to do.

| ✗ | ✓ |
|---|---|
| The user can select **Save** to apply the change | Select **Save** |
| Saving is performed by selecting **Save** | Select **Save** |
| You will then want to select **Save** | Select **Save** |

**Active voice, present tense.** Name the actor.

| ✗ | ✓ |
|---|---|
| The branch will be created | Studio creates the branch |
| The secrets are read by the job | The job reads the secrets |
| An error is shown | Studio shows an error |

Passive is permitted only where the actor is genuinely unknown or irrelevant to
the reader, and naming it would add a concept the page does not otherwise need.

**Condition first, then the action.**

> ✗ Select **Retry** if the connection test fails.

> ✓ If the connection test fails, select **Retry**.

The reader scanning for the action must not act before reading the condition.

**Warnings precede what they guard.** A caution under step 4 that applies to
step 4 has already been violated by a reader who follows steps in order.

### Word choice

**One word for one meaning; one meaning for one word.** Pick a verb per action
and keep it for the life of the page — and ideally the guide.

Choose one from each pair and never mix them on a page: delete/remove,
select/click/choose, enter/type/input, open/launch/start, sign in/log in,
turn on/enable/activate.

The second half of the rule matters as much: do not reuse one word for two
concepts. If `source` means a data source, then a file is a *file*, never a
"source file".

**At most three nouns in a row.** Noun clusters are the densest thing a
second-language reader meets.

> ✗ the secret store connection test result
> ✓ the result of the connection test for the Secret Store

**Finite verbs, not `-ing` forms,** where either works.

> ✗ Following the saving of the Domain, the tab appears.
> ✓ After you save the Domain, the tab appears.

**State the number.** "large", "a while", "a number of", "several" and "shortly"
are not facts. If the limit is 10 MiB, write 10 MiB. If you cannot find the
number, say what the reader observes instead.

**Banned openers.** "There is", "There are", "It is important to note that",
"Please note that", "simply", "just", "easily". Each one delays the sentence's
actual subject.

### Structure

- At most 6 sentences per paragraph.
- At most 10 steps per procedure. An 11-step procedure is two tasks; find the
  seam and give each one its own heading.
- One idea per list item, in parallel grammatical form across the list.
- Tables carry facts, not sentences. A table cell that needs two clauses belongs
  in prose.

### What STE does not mean

- Not a smaller vocabulary for the product's own nouns. Technical terms from the
  glossary are kept in full, always (Part 2).
- Not the removal of nuance. Nuance moves into extra sentences.
- Not the removal of warnings, constraints or caveats. Those are exactly the
  content the standard exists to make unambiguous.
- Not shorter pages. A page in STE is often longer and read faster.

## Part 2 — Terminology from the repo glossary

### Where the glossary is

`CONTEXT.md` at the repo root, or whatever the repo's AGENTS.md names as the
canonical glossary. Entries look like:

```
**Semantic Branch**:
One Intent's complete working world: the selected code branch, the Ephemeral
Workspace, the retained Conversation, and the Intent's durable work artifacts.
_Avoid_: branch (unqualified), workspace, sandbox, agent workspace, worktree.
```

If the repo has no glossary, the product's own UI strings are the vocabulary.
Do not invent a term that appears in neither.

### How to use it

**Look up the concept, not the word.** For each thing the page names, find its
entry and use that entry's bolded term.

**The `_Avoid_` line is binding for that concept.** Those words are the wrong
name for *that* thing. They are frequently the correct name for something else.

**Never grep the `_Avoid_` lines across your draft.** A glossary of a few hundred
entries bans several hundred phrases, and most are banned only in context. A
blanket scan over a real user guide returns overwhelmingly false matches — a
phrase banned as a name for one panel is the literal UI label of another. The
check is per-concept and manual.

### The internal-vocabulary trap

A glossary written for the whole team holds architecture nouns beside
user-facing ones, and usually does not mark which is which. Adopting a term just
because it is canonical will put runtime internals into an end-user page.

Decide by what the reader can see and act on:

| The reader can… | Then |
|---|---|
| see it in the UI, act on it, or is told about it by the product | Name it, using the glossary's term |
| not see it, and never needs to act on it | Do not name it. Describe the effect the reader observes |

Both halves still apply to the banned words: when you describe an internal
concept by its effect, you may not reach for that concept's `_Avoid_` list
either, because those are usually the plausible-sounding wrong names.

Worked example, from a real draft:

> ✗ Any AgentSession already running against the old configuration must restart
> before its next request succeeds.

`AgentSession` is canonical, but its definition is about runtime profiles and
in-process model calls. The reader never sees the word and cannot act on it.

> ✗ Any session already running must restart.

Worse: `session` is on the `_Avoid_` list of two different entries.

> ✓ Work already running against the old configuration must restart before the
> next request succeeds.

### Casing

Glossary terms keep their capitalisation in running prose: the Domain, the
Intent, the Agent, the Data Platform, the Secret Store, the Semantic Branch.
Lowercasing a canonical noun turns a defined concept into a vague English word,
and the reader loses the thread between the guide and the product.

The exception is a quoted UI label, which is reproduced exactly as the product
spells it, in bold, whatever the glossary says.

## Part 3 — When the guide is pinned to the code

Some repos hold their user guide to the implementation with automated checks.
A pure language pass can break them without touching a fact. Before finishing,
find out whether the repo has any of these, and run them:

| Check | What a language pass breaks |
|---|---|
| Quoted-UI-string baselines | Reflowing or re-casing a quoted label |
| Stable heading anchors | Rewriting a heading that external links target |
| Generated command/CLI blocks | Hand-editing inside a generated block |
| Role, capability or provider tables | Editing a table that is generated from code |
| Help-key coverage | Renaming a page that a help link resolves to |

Two standing rules:

- A heading carrying an explicit anchor (`{#some-anchor}`) keeps that anchor.
  Outside links point at it. Rephrase the text, keep the anchor.
- Never hand-edit between generated markers. Change the generator's input and
  re-run it.

In Vibedata Studio these live in `tests/structural/` as `user-guide-ui-strings`,
`user-guide-stable-anchors`, `user-guide-preview-flags`,
`user-guide-roles-parity`, `help-keys-coverage`, and the `docs-*-drift` tests.
Other repos will name them differently or not have them.
