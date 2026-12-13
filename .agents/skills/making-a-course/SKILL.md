---
name: making-a-course
description: Use when writing, extending, or porting a course for LearnAI — the authored source lives in the hoard, and the site serves a port of it. Covers the block model, the access rule, the numbering, and the promise that nothing is invented.
---

# Making a course

A course is written **once, in markdown, in the hoard** — and then ported. The
markdown is the truth; `course-data.ts` is a port of it. Never edit a course in
the port without going back to the source, and never invent a lesson to fill a
gap.

## Where things live

| What | Where |
|---|---|
| **The authored course** | `~/Documents/ymirhome/svartalfaheim/whynotproductions/workspace/aigf/courses/` |
| **The port** | `learnai/src/lib/course-data.ts` |
| **The API** | `learnai/src/app/api/tracks/route.ts` — `contractVersion`, `generatedAt` |
| **The catalogue index** | `…/aigf/courses/INDEX-courses.md` |

## The block model

A lesson's `blocks` are one of six types, and there is no seventh:

```ts
type LessonBlock =
  | { type: 'p';    text: string }
  | { type: 'h';    text: string }
  | { type: 'code'; lang: string; caption?: string; code: string }
  | { type: 'tip';  text: string }
  | { type: 'warn'; text: string }
  | { type: 'try';  text: string }
  | { type: 'table'; header: string[]; rows: string[][]; caption?: string }
```

**Markdown to blocks:**

| In the markdown | Becomes |
|---|---|
| a paragraph | `p` |
| a `##` heading | `h` |
| a fenced block | `code` — keep the language, add a caption only if the prose supplies one |
| `> **TRY:** …` | `try` |
| `> **WARN:** …` | `warn` |
| any other blockquote | `tip` |
| a markdown table | `table` — **not** a fenced text block |

## THE LAWS

1. **Never invent content.** Every title, blurb, tip, warn and code block comes
   from the authored markdown. **A lesson with no runnable code gets no code
   block** — invent a lesson and you have shipped fiction.
2. **The access rule.** `access: 'free' | 'member'` on every track and every
   lesson. **The first track is free in full**; one lesson of each other track is
   free to read. This site is the free, minimal ground and is never paywalled —
   a locked lesson here is a bug, not a business decision.
3. **Duration is a real estimate**, derived from the work the lesson describes.
   A bare-USB image write is not a six-command install.
4. **Difficulty** is honest: `beginner` for a person who has never installed an
   OS, `advanced` only when it is genuinely advanced.
5. **Any change to the payload bumps `contractVersion`.** Consumers refuse a
   shape they do not understand, and they are right to.

## The numbering

Teaching order lives in **`orderedTracks`**, sorted by `number`. The raw array is
append-order — right for git, wrong for a reader. **Never add a card; add a
number.**

```
1  t0  Your Machine          (free, in full)
2  t6  Your Voice
3  t8  Your Coding Desk
4  t10 Working With Coding Agents
5  t9  GitHub and Getting Code Shipped
6  t7  Your First Real Project
7  t11 Managing the Work in the Codebase
8-12  t1..t5  the original five, taught after
```

The original five keep their ids and their content. They are renumbered, never
rewritten.

## The one that will bite you

**`getTrack(id)` looks a track up by ID. A page addressed by slug must search
`orderedTracks.find(t => t.slug === slug)`.** Passing a slug to `getTrack()`
returns `undefined` and every page renders `notFound()` — which produces a
build that succeeds and 404s every route. The `.meta` file will say
`status: 404` and nothing else will complain.

## Verify before you claim it

```bash
cd ~/CodeP/learnai
npx tsc --noEmit                 # clean, apart from two pre-existing errors
npx eslint .
bun run build                   # the new routes appear in the output
bash bin/smoke.sh               # 20 checks, and it is the one that finds the rest
```

**A lesson is not done until `bin/smoke.sh` is green and you have opened the
track page yourself.**
