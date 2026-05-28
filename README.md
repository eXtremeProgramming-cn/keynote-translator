# Keynote Translator

A Claude Code skill for translating Apple Keynote (.key) presentations while preserving all text styling (fonts, sizes, colors, bold/italic attributes).

## How it works

Uses Keynote's AppleScript API to:

1. Extract all text from slides (text items + shapes)
2. Detect multi-style text objects (different colors/fonts per line, bold titles vs regular body, etc.)
3. Replace text with translations
4. Restore paragraph-level and character-level styling that gets lost during text replacement

## Usage

In any Claude Code session, invoke:

```
/keynote-translate
```

Or simply describe what you want: "Translate this keynote to Spanish", "把这个讲稿翻译成法语" etc.

## Key technical insight

AppleScript's `set object text of text item X to "..."` unifies the entire text's style to the first character. To preserve multi-style formatting (e.g., two-line titles with different colors, bold headings with regular body text), you must:

1. Record per-paragraph styles **before** replacement
2. Replace the text
3. Restore styles using `set font/size/color of paragraph N of theText` (paragraph-level operations are reliable; cross-paragraph character-range operations are not)

## Project structure

```
keynote-translator/
├── README.md
└── skills/
    └── keynote-translate/
        └── SKILL.md      # Skill definition with full workflow
```
