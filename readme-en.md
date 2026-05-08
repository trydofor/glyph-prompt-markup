# Project Background

🔖 "Glyph Prompt Markup" is a lightweight prompt markup convention that expresses hierarchy through visible symbols without relying on spaces or indentation.

It solves a small but annoying problem: Markdown nested lists depend on indentation, and when copied and pasted between different tools, indentation may be lost and the original structure may be completely ruined.

## The Problem

```text
# Scene

* Topic A
  + Rule 1
    - Note 2
--- ❌ Lost Indentation ---
# Scene
* Topic A
* Rule 1
* Note 2
--- ✅ Symbol Markup ---
■ Scene
● Topic A
○ Rule 1
◇ Note 2
```

## This Markup

```
■ Format Specification (v2026-05-05)
● Lines starting with "■" indicate the start of a "scene", similar to a title.
● Lines starting with "●" indicate a "topic" inside a "scene", equivalent to a top-level list item.
● Lines starting with "○" indicate a "rule" under a "topic", equivalent to a second-level list item.
● Lines starting with "◇" indicate a "note" under a "rule", equivalent to a third-level list item.
--- Above are list conventions
● Lines starting with three or more ASCII hyphens "---" indicate narrator-style supplements, explanations, or boundary hints, referred to as "hyphen instructions".
● Lines starting with three or more ASCII equals signs "===" indicate the start of a new topic and reduce unwanted carryover from previous context, referred to as "equals instructions".
--- Above are instruction conventions
● Other lines are treated as ordinary text and handled according to default text rules, such as Markdown.
--- Below are scope statements
● This convention is abbreviated as "GPM" and is itself parsed according to GPM. If the semantics cannot be determined, do not force inference; treat it as default text.
● GPM supplements the current text format; it does not replace the default conversation format, nor does it require conversations to reply in GPM.
● Unless the user explicitly requests output in GPM, the assistant should understand GPM but still reply using the current conversation format.
```