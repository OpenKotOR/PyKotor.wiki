# Talk table (TLK) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
  - [1.1 Conventions](#11-conventions)
- [2. StringRefs](#2-stringrefs)
  - [2.1 Fetching a string by StringRef](#21-fetching-a-string-by-stringref)
  - [2.2 StringRef definition](#22-stringref-definition)
  - [2.3 Gender: `dialog.tlk` and `dialogf.tlk`](#23-gender-dialogtlk-and-dialogftlk)
  - [2.4 Alternate talk tables](#24-alternate-talk-tables)
- [3. TLK file format](#3-tlk-file-format)
  - [3.1 File structure](#31-file-structure)
  - [3.2 Header (Table 3.2.1–3.2.2)](#32-header-table-321322)
  - [3.3 String data table (Table 3.3.1–3.3.2)](#33-string-data-table-table-331332)
  - [3.4 String entry table](#34-string-entry-table)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Talk Table (`dialog.tlk`) Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/TalkTable_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/TalkTable_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../TalkTable_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/TalkTable_Format.pdf)).

> **Note:** Written for **Neverwinter Nights**; **TLK v3.0 behavior matches KotOR**. `dialog.tlk` / `dialogf.tlk` and StrRef rules are the same in practice.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Talk table (TLK)*

---

## 1. Introduction

Games ship in **multiple languages**. **`dialog.tlk`** (and **`dialogf.tlk`** for feminine variants where used) holds **user-visible** strings so other data files can stay shared across locales (except VO audio). Only **one** language’s text is stored per TLK, which saves space.

### 1.1 Conventions

**Little-endian** byte order (Intel). Multi-byte integers: **least significant byte first**.

**Example:** **258** (`0x0102`) as **uint32**: `0x02`, `0x01`, `0x00`, `0x00`.

| Term | Meaning |
|------|---------|
| **WORD** | 16-bit unsigned |
| **DWORD** | 32-bit unsigned |
| **FLOAT** | 32-bit IEEE 754 |

---

## 2. StringRefs

### 2.1 Fetching a string by StringRef

The engine looks up text by **StringRef** (**StrRef**): an integer **ID** that is **stable across language builds**; the **bytes in the TLK** change per language.

### 2.2 StringRef definition

- **StrRef** is a **32-bit** index into the TLK’s **string data** list (see [§3.3](#33-string-data-table-table-331332)).
- **Invalid:** **`0xFFFFFFFF`** (**−1** as signed) → treat as **no** string (blank / not found).
- **Valid range:** up to **`0x00FFFFFF`** (**16,777,215**). Values above that: **upper bytes masked to 0** (e.g. **`0x01000001`** → StrRef **1**), except when **special bits** apply ([§2.4](#24-alternate-talk-tables)).

APIs should return **whether** the StrRef **exists**, distinct from “empty but valid” text.

### 2.3 Gender: `dialog.tlk` and `dialogf.tlk`

For non-English (and similar) where PC **gender** changes wording, two files are used:

- **`dialog.tlk`** — masculine / default phrasing where gendered.
- **`dialogf.tlk`** — feminine phrasing for the same StrRef where it differs.

For **gender-neutral** lines, both files typically carry the **same** text.

### 2.4 Alternate talk tables

A module can use an **extra** TLK besides the main **`dialog.tlk`**.

**Bit `0x01000000`** on the StrRef:

- **Clear** — resolve against normal **`dialog.tlk`** (and normal gender file).
- **Set** — resolve against the **module’s alternate** TLK (same index, masked).

If the alternate TLK is **missing**, **fails to load**, or **lacks** that entry, **fall back** to the standard **`dialog.tlk`** entry.

**Examples**

- **`0x00000005`** → StrRef **5** in **`dialog.tlk`**.
- **`0x01000005`** → StrRef **5** in the **alternate** TLK; on failure, use **`0x00000005`**.

Alternate file **path/name** is **not** part of the TLK binary spec (see module / engine rules). If a **feminine** alternate exists, place **`customF.tlk`** (naming as in the PDF, e.g. **`customspellsF.tlk`**) **next to** the masculine/neutral alternate (**`customspells.tlk`**).

> Custom-module StrRefs also interact with **[localized strings / GFF](Bioware-Aurora-LocalizedStrings)** (**`0x01000000`** in **`Mod_CustomTlk`** flows).

---

## 3. TLK file format

This document describes **TLK version 3.0** (**`V3.0`**).

### 3.1 File structure

**Figure 3.1 — TLK layout**

```text
Start of file
├── Header
├── String Data Table     (StringCount fixed-size elements, contiguous after header)
└── String Entry Table    @ StringEntriesOffset (packed UTF-8 / local encoding text, no NUL terminators)
```

*(The PDF figure also labels a **StringDataOffset**; **Table 3.2.1** in the extract lists **`StringEntriesOffset`** only. Implementations treat the **string data table** as immediately following the **header** of known size.)*

### 3.2 Header (Table 3.2.1–3.2.2)

#### Table 3.2.1: `dialog.tlk` header

| Value | Type | Description |
|-------|------|-------------|
| `FileType` | 4 × `char` | **`"TLK "`** |
| `FileVersion` | 4 × `char` | **`"V3.0"`** |
| `LanguageID` | DWORD | Language of strings in **this** file ([Table 3.2.2](#table-322-language-ids)) |
| `StringCount` | DWORD | Number of **string data elements** |
| `StringEntriesOffset` | DWORD | Byte offset from **file start** to the **string entry table** (text blob region) |

Non-English builds normally ship **`dialog.tlk`** + **`dialogf.tlk`** as a pair.

#### Table 3.2: Language IDs

| Language | ID |
|----------|-----|
| English | 0 |
| French | 1 |
| German | 2 |
| Italian | 3 |
| Spanish | 4 |
| Polish | 5 |
| Korean | 128 |
| Chinese Traditional | 129 |
| Chinese Simplified | 130 |
| Japanese | 131 |

---

### 3.3 String data table (Table 3.3.1–3.3.2)

**`StringCount`** elements, packed **immediately after** the header. **StrRef *n*** selects **element *n*** (0-based).

#### Table 3.3.1: String data element

| Value | Type | Description |
|-------|------|-------------|
| `Flags` | DWORD | [Bit flags](#table-332-string-flags) |
| `SoundResRef` | 16 × `char` | Voice-over **WAV** ResRef; unused bytes **NUL** |
| `VolumeVariance` | DWORD | Unused (v3.0 doc) |
| `PitchVariance` | DWORD | Unused (v3.0 doc) |
| `OffsetToString` | DWORD | Byte offset **from `StringEntriesOffset`** to **start** of this string’s text |
| `StringSize` | DWORD | **Byte** length of text (**no** trailing NUL stored) |
| `SoundLength` | FLOAT | VO duration (**seconds**). **Pre‑v3.0** TLKs omit this; readers should use **0.0**. |

#### Table 3.3.2: String flags

| Name | Value | Meaning |
|------|-------|---------|
| `TEXT_PRESENT` | `0x0001` | **Set** — text exists: read **`OffsetToString`** / **`StringSize`** relative to **`StringEntriesOffset`**. **Clear** — no text; return **empty** string. |
| `SND_PRESENT` | `0x0002` | **Set** — **`SoundResRef`** is valid. **Clear** — treat as **empty** ResRef. |
| `SNDLENGTH_PRESENT` | `0x0004` | **Set** — **`SoundLength`** is valid. **Clear** — **0.0** s. |

---

### 3.4 String entry table

Starts at **`StringEntriesOffset`** and runs to **EOF**. Holds **raw** string bytes (not NUL-terminated); strings are **concatenated** back-to-back. Each **string data element** points into this block via **`OffsetToString`** + **`StringSize`**.

---

## See also

| Resource | Notes |
|----------|--------|
| [TLK-File-Format](TLK-File-Format) | KotOR TLK implementation |
| [TSLPatcher TLKList Syntax](TSLPatcher-TLKList-Syntax) | Editing TLK |
| [Bioware-Aurora-LocalizedStrings](Bioware-Aurora-LocalizedStrings) | StrRef + embedded strings |
| [KEY-File-Format](KEY-File-Format) | Resource resolution |

---

*Edition notes: Per-page BioWare headers removed. Prose lightly edited for grammar (including original **“the all”** / **english** phrasing in §2.3). Clarified **SoundLength** for pre‑v3.0 readers. [§3.1](#31-file-structure) notes the PDF figure’s **StringDataOffset** vs header table fields.*
