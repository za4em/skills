---
name: unfold
description: Unfold existing changes into small, logical, reviewer-friendly commits ordered from architectural blueprint to concrete implementation, without adding behavior; only minimal TODO comments may be authored to mark intentional gaps. Use only when the user explicitly invokes `$unfold`; never trigger automatically. Invocation means the changes should be split, even when one commit might seem acceptable.
---

# Unfold

## Purpose

Turn a large working-tree change into a sequence of small commits that lets a
reviewer build a mental model from domain concepts and public boundaries down
to concrete behavior.

This is a manual-only skill. When invoked, assume a split is required. Do not
spend time deciding whether a single commit would be sufficient.

This is a history-only operation with one narrow exception. Partition and
commit the changes that already exist. Do not add behavior, create tests,
introduce fakes, insert executable placeholders, reformat code, or otherwise
improve the working tree. A minimal TODO comment may be written to identify an
intentionally missing function or implementation in an intermediate commit.

## Commit skill dependency

Read `../commit/SKILL.md` before committing when repository context is missing,
the changes are unfamiliar, or commit-message and staging rules are needed.
Follow its message format and quality rules. This skill overrides its
"stage all changes" instruction: stage only the slice for the next planned
commit, then repeat until all in-scope changes are committed.

## Core principles

- Make each commit explain one idea at one abstraction level in one domain.
- Order commits from blueprint to realization.
- Every committed non-comment line must come from the changes present when the
  skill was invoked. The complete commit sequence must reproduce those changes
  without adding, removing, or rewriting executable content.
- Prefer a clear architectural progression over buildable intermediate
  commits. Blueprint commits may intentionally fail to compile when later
  commits provide the implementation.
- Never modify executable code merely to make an intermediate commit compile
  or pass.
- The only authored content allowed is a concise, language-appropriate TODO
  comment such as `// TODO: implement calculateTotal`. Put it beside an empty
  implementation, unresolved call, or other intentional gap. Do not use the
  comment to explain ordinary code.
- Remove a temporary TODO comment in the later commit that resolves its gap.
  Leave it in the final tree only when the final change intentionally remains
  incomplete and the comment is still accurate.
- If test changes already exist, place them where they best explain the
  existing change. Never author tests as part of this skill.
- Separate mechanical moves, renames, and formatting from behavioral changes.
- Treat 200 changed lines as a review warning, not a hard limit. A larger
  commit is acceptable only when the change is truly atomic, such as generated
  output, a schema snapshot, or one indivisible migration.
- Do not split by file count alone. Split by domain, responsibility, and
  abstraction boundary.
- Do not combine unrelated domains merely because they share a layer.

## Abstraction order

Within each domain, prefer this sequence:

1. **Domain vocabulary and models**
   - Commit existing changes to domain types, entities, value objects, schemas,
     errors, and their intrinsic invariants.

2. **Public contracts and boundaries**
   - Commit existing public function signatures, interfaces, ports, protocols,
     events, and higher-level APIs before their implementations.
   - A partial patch may contain only a function declaration or outer shape,
     even if that commit does not compile or work.
   - Do not invent an empty body or executable placeholder. Select only code
     already in the starting change. A TODO comment may mark why the selected
     blueprint is intentionally incomplete.

3. **Behavioral skeleton and application flow**
   - Commit existing use-case structure, orchestration, calls between public
     functions, dependency wiring, and adapter seams.
   - Calls may refer to functions that do not exist until a later commit.
   - Leave algorithms and infrastructure details for later commits when the
     starting diff allows that separation.

4. **Concrete implementation**
   - Commit the existing function bodies, adapters, algorithms, persistence,
     internal helpers, validation details, and error handling.
   - Split independent existing behaviors or adapters into separate commits.

If the starting diff already contains behavior-preserving renames, file moves,
extractions, or dependency changes, put them in an optional preparatory commit.
Put existing integration cleanup, documentation, or generated artifacts in
separate commits when they are independently reviewable.

When multiple domains change, complete a coherent sequence for one domain at a
time unless a shared foundation must come first. Never make one "all models"
or "all implementations" commit spanning unrelated domains.

## Workflow

1. **Inspect.** Run `git status --short`, review staged and unstaged diffs,
   inspect size with `git diff --stat` or `--numstat`, and read the recent log.
   Understand the domain and purpose of every changed hunk before staging.

2. **Plan.** Order small commits by domain and abstraction level. Give each one
   a single intent and approximate size. Aim for at least two commits, split
   non-atomic changes near 200 lines, and identify any intentional compile
   failure or temporary TODO.

3. **Prepare the index.** Record existing staged changes before reorganizing
   them. If needed, unstage without changing the working tree. Never discard
   changes or run formatters, fixers, or generators.

4. **Commit each slice.** Stage with explicit paths or `git add -p`; use
   intent-to-add for new files and patch editing for mixed hunks. Stage only
   existing executable content plus permitted TODO comments. Review the staged
   diff, then commit using the commit skill's message rules.

5. **Verify.** Review the resulting commits in order. Confirm all starting
   changes were committed, no executable content was authored, and temporary
   TODO comments were removed when resolved. Report the sequence and any
   intentionally large or non-compiling commit.

## Reviewability checks

Before accepting a commit, ask:

- Can a reviewer name its single purpose without reading the next commit?
- Does it introduce concepts before using them?
- Is the public contract visible before its internal machinery?
- Does it avoid mixing domains or unrelated cleanup?
- Can it be reverted without damaging an unrelated behavior?
- If it is intentionally incomplete, is the expected failure obvious and
  resolved by a named later commit?
- Does every staged executable line come from the starting change, with no
  authored scaffolding or cleanup?
- Is every authored TODO comment necessary, specific, and either removed when
  resolved or still accurate in the final tree?
- Is any size above 200 changed lines justified by atomicity rather than
  convenience?

If any answer is no, repartition the staged patch.
