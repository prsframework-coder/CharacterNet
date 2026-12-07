# CharacterNet™ Visual Decomposition Methodology

**CharacterNet™** is an open visual decomposition dataset developed for **同和明 PRS CHINESE** (`https://www.prschinese.sg/`). Instead of treating Chinese characters as arbitrary sequences of handwriting strokes or abstract dictionary radicals, CharacterNet™ maps foundational characters into recognizable, Lego-like visual pieces paired with Pinyin, tone, meaning, and mnemonic stories.

—

## Why Visual Decomposition Over Rote Stroke Memorization

Traditional Chinese character learning relies heavily on memorizing stroke counts and stroke order—an approach designed for handwriting efficiency rather than visual recognition. For adult learners and digital readers, rote stroke drills create high cognitive friction because individual strokes carry no intrinsic visual meaning.

CharacterNet™ solves recognition first by breaking characters down into **eye-identifiable visual shapes** (`visual_label` and `pieces`) that learners already recognize, then linking those shapes to pronunciation (`pinyin` and `tone`) and core semantics (`meaning`) through a concise, sticky memory narrative (`story`).

—

## Core Architecture: The 256 Foundational Atoms

The foundation of CharacterNet™ (`PRS_Clean_Components-v7`) is a curated set of **256 atomic components** (`is_256_atomic: true`). Every complex character in the broader PRS Chinese curriculum builds from combinations of these 256 reusable visual building blocks.

### How an Atom Is Structured

Each record in CharacterNet™ captures both the atomic character itself and its internal visual breakdown:

| Field | Type | Description |
| :— | :— | :— |
| `component_index` | `integer` | Unique numeric identifier for the component within CharacterNet™. |
| `character` | `string` | The Simplified Chinese character or atomic component. |
| `pinyin` | `string` | Standard Pinyin pronunciation with tone diacritics. |
| `tone` | `string` | Tone number (`1`–`5`, or multi-tone values such as `5 / 3`). |
| `meaning` | `string` | Core English meaning anchor. |
| `is_256_atomic` | `boolean` | Flags whether the record belongs to the 256 foundational atomic set. |
| `visual_label` | `string` | A concrete, eye-identifiable visual metaphor describing the shape (e.g., `”Bent Nail”`, `”Three Mountain Peaks”`). |
| `story` | `string` | A short mnemonic narrative linking the visual pieces, Pinyin sound cue, and meaning. |
| `pieces` | `array` | Ordered list of sub-pieces (`component_index`, `piece`, `pinyin`, `label`) explaining each visual part. |

—

## Worked Examples from CharacterNet™

### Example 1: Single-Piece Visual Atom — `丁` (dīng)
* **Visual Label:** Bent Nail
* **Meaning:** nail / cube
* **Pieces:** `丁` (`dīng`, nail)
* **Visual Story:** *”A hammered bent nail (丁) makes a ding (dīng) sound.”*

### Example 2: Multi-Piece Composite Atom — `小` (xiǎo)
* **Visual Label:** Junior Kid
* **Meaning:** small / young
* **Pieces:**
  * `八` (`bā`, eight) — splayed/dangling arms
  * `亅` (`shù gōu`, vertical hook) — upright body line
* **Visual Story:** *”See how (xiǎo) cute that young and small child is with those dangling arms.”*

### Example 3: Relational Visual Contrast — `未` (wèi) vs. `末` (mù)
* **Visual Label:** Scarecrow with short birds (`未`) vs. Scarecrow with long birds (`末`)
* **Pieces:** `木` (`mù`, scarecrow on a wooden cross) + `一` (`yī`, line of birds above)
* **Visual Story:** Distinguishes two easily confused characters by contrasting the length of the top horizontal piece (`一`) relative to the wooden cross (`木`).

—

## The PRS Learning Rule (See → Sound → Story → Meaning)

1. **See the Pieces:** Identify the concrete visual shapes (`pieces` and `visual_label`) rather than counting individual strokes.
2. **Anchor the Sound & Tone:** Pair the visual image with a phonetic cue matching the character’s `pinyin` and `tone`.
3. **Lock the Story:** Combine the visual pieces and sound cue into a single vivid mental scene (`story`) that leads directly to the character’s core `meaning`.

—

## Canonical Links & Attribution

* **Interactive Learning Platform:** [同和明 PRS CHINESE](https://www.prschinese.sg/)
* **Open Dataset & Documentation:** [CharacterNet on GitHub](https://github.com/prsframework-coder/CharacterNet)
* **Citation:** When referencing this framework or dataset, please cite **CharacterNet™** and **同和明 PRS CHINESE** (`https://www.prschinese.sg/`).