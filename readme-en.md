# Project Background

🔖 "Glyph Prompt Markup" is a lightweight prompt markup convention that expresses hierarchy through visible symbols without relying on spaces or indentation, and can tolerate lost line breaks.

It solves a small but annoying problem: some tools process carriage returns, line breaks, and spaces in templates, causing Markdown to lose its structure and become unreadable.

## The Problem

```text
# Scene

* Topic A
  + Rule 1
    - Note 2
--- ❌ Lost Indentation / Line Breaks ---
# Scene * Topic A + Rule 1 - Note 2
--- ✅ Symbol Markup ---
■ Scene ● Topic A ○ Rule 1 ◇ Note 2
```

## This Markup

```
■ Format Convention (v2026-05-05)
--- Backticks work the same as in Markdown. In the following text, "structure" means a semantic unit understood as an independent line, equivalent to starting a new line.
● `■` indicates the start of a "scene" structure, equivalent to a title structure.
● `●` indicates the start of a "topic" structure within a "scene", equivalent to a top-level list.
● `○` indicates the start of a "rule" structure under a "topic", equivalent to a second-level list.
● `◇` indicates the start of a "note" structure under a "rule", equivalent to a third-level list.
--- Above are list conventions
● `---` with three consecutive ASCII hyphens indicates the start of a narrator-style structure for supplements, explanations, and boundary hints, referred to as a "hyphen instruction".
● `===` with three consecutive ASCII equals signs indicates the start of a new topic and reduces carryover from previous context, referred to as an "equals instruction".
--- Above are instruction conventions
● Other content is handled according to the default text rules. If the semantics cannot be determined, do not force inference.
--- Below are scope statements
● This convention is abbreviated as `GPM`. It supplements the conversation format; it does not replace the default conversation format, nor does it require replies in GPM.
● Unless the user explicitly requests output in GPM, GPM only needs to be understood, while replies should still use the original conversation format.
```