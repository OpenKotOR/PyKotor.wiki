# Localized strings (CExoLocString) — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. StringRef](#1-stringref)
- [2. Embedded strings with language IDs](#2-embedded-strings-with-language-ids)
  - [Table 2: Language IDs](#table-2-language-ids)
- [3. Gender](#3-gender)
- [4. LanguageID and gender combination](#4-languageid-and-gender-combination)
- [5. Procedure to fetch LocString text](#5-procedure-to-fetch-lostring-text)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine LocalizedStrings Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/LocalizedStrings_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/LocalizedStrings_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../LocalizedStrings_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/LocalizedStrings_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; **CExoLocString / LocString behavior matches KotOR**. Examples may mention NWN-only details; the selection rules and IDs are the same in practice.

This document assumes familiarity with the **[talk table (TLK)](TLK-File-Format)** — see also **[Bioware Aurora TalkTable](Bioware-Aurora-TalkTable)**.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Localized strings*

---

## 1. StringRef

A **CExoLocString** (**LocString**) always contains a **StrRef**: a **32-bit unsigned** index into the **talk table** (`dialog.tlk` and friends). The table holds user-visible strings; localized builds ship translated TLKs.

- **`0xFFFFFFFF`** (**4294967295**) — **invalid** StrRef; no TLK lookup.
- **Maximum valid StrRef:** **`0x00FFFFFF`** (**16777215**).

For TLK layout and StrRef usage, see **[TLK-File-Format](TLK-File-Format)** and **[Bioware-Aurora-TalkTable](Bioware-Aurora-TalkTable)**.

---

## 2. Embedded strings with language IDs

If StrRef is **invalid** (`0xFFFFFFFF`), the engine does **not** use the talk table for the primary lookup; **embedded** strings inside the LocString carry the text.

A LocString may contain **zero or more** embedded entries, each with a **language ID**. The active **user language** comes from the talk table / game configuration.

### Table 2: Language IDs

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

## 3. Gender

Each substring is also tagged with **gender** for localization:

| Value | Meaning |
|-------|---------|
| **0** | Neutral or masculine |
| **1** | Feminine |

Some languages need different wording by PC gender; this flag selects the right embedded (or TLK) string.

---

## 4. LanguageID and gender combination

On disk and in memory, **language** and **gender** are often stored as one **combined ID**:

```text
CombinedID = 2 × LanguageID + Gender
```

**Gender:** **0** = neutral/masculine, **1** = feminine.

This matches how LocString **substrings** are serialized in **[GFF §4.6 CExoLocString](Bioware-Aurora-GFF#46-cexolocstring)** (substring **StringID** field).

---

## 5. Procedure to fetch LocString text

When resolving text, track both the **string** and whether a **valid** string was found. A string may be **intentionally blank**, so callers need a **success/failure** (or equivalent) distinct from “empty text.”

1. Read the user’s **language ID** from the talk table / game settings and determine **gender** (e.g. speaking PC in a conversation).
2. If an **embedded** substring matches **language + gender**, use it and **succeed**.
3. Otherwise, if **StrRef** is valid, look up **StrRef** in the talk table **with gender**. If found, **succeed**.
4. If TLK has no entry for that StrRef, check whether **fallback search** is enabled (default **on**; rarely off).
5. If search is **off**, **fail** and return blank (or caller-defined behavior).
6. If search is **on**, scan **other** embedded languages in order: **English → French → German → Italian → Spanish**. *(The PDF lists only these as fallbacks.)* Use the **first** match and **succeed**; if none, **fail** and return blank.

> **Toolset vs game:** If both embedded strings and a valid StrRef exist, behavior can vary; the toolset often prefers embedded text when it matches the user language (see conceptual **CExoLocString** in [GFF §2.2](Bioware-Aurora-GFF#22-field-data-types) and binary layout in [GFF §4.6](Bioware-Aurora-GFF#46-cexolocstring)).

---

## See also

| Resource | Notes |
|----------|--------|
| [GFF-File-Format](GFF-File-Format) | CExoLocString in GFF |
| [Bioware-Aurora-GFF](Bioware-Aurora-GFF) | Binary layout **§4.6 CExoLocString** |
| [TLK-File-Format](TLK-File-Format) | Talk table and StrRef |
| [Bioware-Aurora-TalkTable](Bioware-Aurora-TalkTable) | Aurora talk table spec |
| [KEY-File-Format](KEY-File-Format) | Resource resolution |

---

*Edition notes: Per-page BioWare headers removed. Typo fixes: **“an 32-bit”** → **a 32-bit**; **“return … a indicate”** → **indicate**. Anchor link to GFF **§4.6** uses the heading slug from [Bioware-Aurora-GFF](Bioware-Aurora-GFF); if your renderer differs, search that page for **CExoLocString**.*
