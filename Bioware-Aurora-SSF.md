# SSF (sound set file) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
- [2. Overall file layout](#2-overall-file-layout)
- [3. Header format (Table 3)](#3-header-format-table-3)
- [4. Entry table](#4-entry-table)
- [5. Data table (Table 5)](#5-data-table-table-5)
- [6. Entry meanings (Table 6)](#6-entry-meanings-table-6)
- [7. SoundSet 2DA files](#7-soundset-2da-files)
  - [7.1 `soundset.2da` (Table 7.1)](#71-soundset2da-table-71)
  - [7.2 `soundsettype.2da` (Table 7.2)](#72-soundsettype2da-table-72)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine SSF Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/SSF_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/SSF_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../SSF_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/SSF_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; **SSF layout and entry indices match KotOR**. QuickChat / henchman notes reflect NWN multiplayer; the binary format is the same.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Sound set file (SSF)*

---

## 1. Introduction

A **sound set file (SSF)** lists **WAV** ResRefs and **TLK** string refs for creature/PC barks: battle cries, pain, death, social lines, QuickChat, etc. The engine shows the string (e.g. over the head + message log) and plays the sound.

---

## 2. Overall file layout

An SSF has **three** parts: **header**, **entry table**, **data table**.

**Figure 2 — SSF structure**

```text
Start of file
├── Header
├── Entry Table   @ TableOffset (array of DWORD offsets into file)
└── Data Table    (packed records; each offset from Entry Table)
```

---

## 3. Header format (Table 3)

Current header is **40 bytes** (includes reserved padding for future fields).

| Field | Size / type | Description |
|-------|-------------|-------------|
| `FileType` | 4 × `char` | **`"SSF "`** |
| `FileVersion` | 4 × `char` | **`"V1.0"`** |
| `EntryCount` | `uint32` | Number of **DWORD** offsets in the entry table |
| `TableOffset` | `uint32` | Byte offset to **entry table** from file start |
| `Padding` | 24 bytes | **NUL** padding |

---

## 4. Entry table

Array of **`EntryCount`** **32-bit** values. Each value is a **byte offset** from the **start of the file** to one **data record** in the data table.

Offsets allow future **variable-length** records; today each record is **fixed size** ([Table 5](#5-data-table-table-5)).

**Figure 4 — Entry table**

```text
Entry 0 … Entry 1 … Entry 2 … Entry N−1    (N = EntryCount)
```

---

## 5. Data table (Table 5)

One **fixed-size** object per entry, laid out back-to-back. Offsets come from the [entry table](#4-entry-table).

**Figure 5 — Data table**

```text
Data 0 … Data 1 … Data 2 … Data N−1    (N = EntryCount)
```

#### Table 5: Data record format

| Field | Size / type | Description |
|-------|-------------|-------------|
| `ResRef` | 16 × `char` | **WAV** ResRef (no extension). Up to **16** characters; must exist in game resources ([KEY](KEY-File-Format) / BIF / override / HAK). Prefer **mono** for 3D positional playback. |
| `StringRef` | `uint32` | **StrRef** into `dialog.tlk` for floating text. **`0xFFFFFFFF`** = no text. |

---

## 6. Entry meanings (Table 6)

Entry **numbers** in the PDF are **1-based**; **array index** = **Entry − 1**.

**QuickChat (NWN):** press **`V`**, then the **type** key, then the **line** key (e.g. **Attack** = **V W E** as in the original doc).

**`*` on a name:** that line can **issue orders** to the player’s **associates** (henchmen, summons, etc.) in NWN.

#### Table 6: Sound set entries

| Entry | Index | Name | QChat | Comments |
|-------|-------|------|-------|----------|
| 1 | 0 | Attack* | E | Command group to attack |
| 2 | 1 | Battle cry 1 | R | |
| 3 | 2 | Battle cry 2 | R | |
| 4 | 3 | Battle cry 3 | R | |
| 5 | 4 | Heal me* | D | Heal speaker |
| 6 | 5 | Help | W | |
| 7 | 6 | Enemies sighted | A | |
| 8 | 7 | Flee | S | |
| 9 | 8 | Taunt | T | When using Taunt skill |
| 10 | 9 | Guard me* | F | Guard speaker |
| — | — | **Combat shouts** | QChat **W** | *(PDF section header)* |
| 11 | 10 | Hold* | X | Hold spot; stop moving |
| 12 | 11 | Attack grunt 1 | | Short grunt |
| 13 | 12 | Attack grunt 2 | | Moderate effort |
| 14 | 13 | Attack grunt 3 | | Grunt of effort |
| 15 | 14 | Pain grunt 1 | | Short |
| 16 | 15 | Pain grunt 2 | | Pained |
| 17 | 16 | Pain grunt 3 | | Pained |
| 18 | 17 | Near death | | |
| 19 | 18 | Death | | |
| 20 | 19 | Poisoned | | |
| 21 | 20 | Spell failed | | |
| — | — | **Combat events** | | *(PDF section header)* |
| 22 | 21 | Weapon ineffective | | |
| 23 | 22 | Follow me* | E | Follow speaker |
| 24 | 23 | Look here | W | |
| 25 | 24 | Group party | D | |
| — | — | **Exploration** | QChat **E** | *(PDF section header)* |
| 26 | 25 | Move over | S | |
| 27 | 26 | Pick lock | W | |
| 28 | 27 | Search | E | |
| 29 | 28 | Go stealthy | G | |
| 30 | 29 | Can do | C | |
| 31 | 30 | Cannot do | X | |
| — | — | **Tasks** | QChat **D** | *(PDF section header)* |
| 32 | 31 | Task complete | A | |
| 33 | 32 | Encumbered | | |
| 34 | 33 | Selected | | |
| 35 | 34 | Hello | S | |
| 36 | 35 | Yes | D | |
| 37 | 36 | No | W | |
| 38 | 37 | Stop | E | |
| 39 | 38 | Rest | C | |
| 40 | 39 | Bored | X | |
| * | * | *Social* | *(QChat **S**)* | *Category (PDF)* |
| 41 | 40 | Goodbye | A | |
| 42 | 41 | Thank you | X | |
| 43 | 42 | Laugh | W | |
| 44 | 43 | Cuss | C | |
| 45 | 44 | Cheer | D | |
| 46 | 45 | Something to say | S | |
| 47 | 46 | Good idea | A | |
| 48 | 47 | Bad idea | Z | |
| — | — | **Feelings** | QChat **X** | *(PDF section header)* |
| 49 | 48 | Threaten | E | |

---

## 7. SoundSet 2DA files

### 7.1 `soundset.2da` (Table 7.1)

Central list of **SSF** soundsets. Creatures store an **integer row index** into this 2DA (not the SSF ResRef) to save network traffic; the client resolves the **SSF** ResRef locally.

| Column | Type | Description |
|--------|------|-------------|
| `LABEL` | String | Editor label |
| `RESREF` | String | SSF file ResRef (≤16 chars) |
| `STRREF` | Integer | TLK string for UI |
| `GENDER` | Integer | **0** male, **1** female |
| `TYPE` | Integer | Row in **`soundsettype.2da`** |

**Toolset:** does not list rows with **`STRREF` ≤ 0**. **`TYPE`** filters PC creation and toolset **Soundset** picker.

### 7.2 `soundsettype.2da` (Table 7.2)

| Column | Type | Description |
|--------|------|-------------|
| `LABEL` | String | Editor label |
| `STRREF` | Integer | TLK name for this type |

**Special case:** **`TYPE` = 0** = **player** soundsets (character creation).

---

## See also

| Resource | Notes |
|----------|--------|
| [SSF-File-Format](SSF-File-Format) | KotOR SSF notes |
| [GFF-File-Format](GFF-File-Format) | GFF / resources |
| [TSLPatcher SSFList Syntax](TSLPatcher-SSFList-Syntax) | Patching SSF |
| [TLK-File-Format](TLK-File-Format) | StrRef / talk table |
| [KEY-File-Format](KEY-File-Format) | Resolution order |

---

*Edition notes: Per-page BioWare headers removed. Typos: **specfiies** → implied in “header specifies”; **summonded** → **summoned** in the QuickChat footnote. Original PDF section “1. Data Table” under the entry table is renumbered to **[§5](#5-data-table-table-5)** for clarity. Category rows in Table 6 are italicized pseudo-rows matching the PDF’s grouped layout; numeric **Entry** / **Index** columns follow BioWare 1-based entry numbering (indices **0–48** for **49** slots).*
