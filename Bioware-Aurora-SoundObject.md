# Sound object (UTS) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
- [2. Sound struct](#2-sound-struct)
  - [2.1 Common sound fields (Table 2.1)](#21-common-sound-fields-table-21)
    - [Looping and random behavior](#looping-and-random-behavior)
  - [2.2 Sound blueprint fields (Table 2.2)](#22-sound-blueprint-fields-table-22)
  - [2.3 Sound instance fields (Table 2.3)](#23-sound-instance-fields-table-23)
  - [2.4 Sound game instance fields (Table 2.4)](#24-sound-game-instance-fields-table-24)
- [3. 2DA files referenced by sound fields](#3-2da-files-referenced-by-sound-fields)
  - [3.1 Priority groups (`prioritygroups.2da`)](#31-priority-groups-prioritygroups2da)
  - [3.2 Default values (`sounddefaultspos` / `sounddefaultstim`)](#32-default-values-sounddefaultspos--sounddefaultstim)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Sound Object Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/SoundObject_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/SoundObject_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../SoundObject_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/SoundObject_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; the **UTS / sound struct layout matches KotOR**. DM Client / ambient tooling wording may still reflect NWN.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Sound object*

---

## 1. Introduction

A **sound object** is an **area** sound source: **positional** (3D/pan/volume by distance) or **area-wide** (uniform volume, no directionality).

Sounds use **[GFF](Bioware-Aurora-GFF)**.

- **Blueprint** — **`.uts`**, **`FileType`** **`"UTS "`**.
- **Instance** — **Sound** struct inside the area **GIT**.

---

## 2. Sound struct

Some fields exist only on **blueprints** or **instances**. **List** fields note element **StructID**s.

### 2.1 Common sound fields (Table 2.1)

Present on **every** Sound struct.

| Label | Type | Description |
|-------|------|-------------|
| `Active` | BYTE | **1** = playing; **0** = inactive (no WAVs). Inactive sounds can be **script-activated**. |
| `Continuous` | BYTE | **1** = single WAV **loops** seamlessly forever. **0** = one or more WAVs played per rules below (sequence/random/gaps). |
| *(continuous)* | — | If **`Continuous` = 1**, these are **ignored** (treated as **0**): **`Interval`**, **`IntervalVrtn`**, **`PitchVariation`**, **`Random`**, **`RandomPosition`**, **`RandomRangeX`**, **`RandomRangeY`**, **`VolumeVrtn`**. |
| `Elevation` | FLOAT | Height offset from placed XYZ; audio emanates from elevated point (may be negative). |
| `Hours` | DWORD | Bitmask — **bit *n*** = active at hour **n** (bit 0 = 00:00, bit 6 = 06:00, bit 14 = 14:00, …). |
| `Interval` | DWORD | **Milliseconds** between WAVs in the list (non-continuous). |
| `IntervalVrtn` | DWORD | **±ms** jitter: each gap, add random **\[−IntervalVrtn, +IntervalVrtn\]** to **`Interval`**; if result is negative, use **0** (play next immediately). |
| `LocName` | CExoLocString | Toolset palette / Sound Properties **name** — **not** shown in-game. |
| `Looping` | BYTE | **1** = repeat list behavior; **0** = play list **at most once** then go inactive. |
| `MaxDistance` | FLOAT | **Meters** — beyond this, inaudible. **≥ `MinDistance`**. |
| `MinDistance` | FLOAT | **Meters** — inside this, full volume. **≤ `MaxDistance`**. |
| `PitchVariation` | FLOAT | **Octaves** of random pitch per play (**0**–**1.0**). **0** = normal pitch; **1** = up to ±1 octave. |
| `Positional` | BYTE | **1** = positional (distance + stereo pan). **0** = area-wide (no position panning). |
| `Priority` | BYTE | Row in **`prioritygroups.2da`** ([§3.1](#31-priority-groups-prioritygroups2da)). |
| `Random` | BYTE | **1** = pick next WAV **at random**. **0** = **sequential** order. |
| `RandomPosition` | BYTE | **1** = randomize origin within **`RandomRangeX`** / **`RandomRangeY`**. **0** = fixed. **Ignored** if **`Positional` = 0**. |
| `RandomRangeX` | FLOAT | Random offset **meters** along X (with Y row). |
| `RandomRangeY` | FLOAT | Random offset **meters** along Y. Ignored if **`Positional` = 0** or **`RandomPosition` = 0**. |
| `Sounds` | List | WAV list — each element **StructID 0**, single **`Sound`** (**CResRef**). |
| `Tag` | CExoString | Sound tag (≤ **32** chars). |
| `TemplateResRef` | CResRef | **Blueprint:** should match **`.uts`** filename. **Instance:** source blueprint ResRef. |
| `Times` | BYTE | **0** = use **`Hours`**. **1** = Day, **2** = Night, **3** = Always. Day/night from module **`Mod_DawnHour`** / **`Mod_DuskHour`** ([IFO Table 2.1](Bioware-Aurora-IFO#21-fields-created-by-toolset-table-21)). |
| `Volume` | BYTE | **0** (quiet) – **127** (full). |
| `VolumeVrtn` | BYTE | **±** volume jitter: add random **\[−VolumeVrtn, +VolumeVrtn\]** to **`Volume`**, clamp **0–127**. |

#### Wave list entry (StructID 0)

| Label | Type | Description |
|-------|------|-------------|
| `Sound` | CResRef | **WAV** ResRef. |

<a id="looping-and-random-behavior"></a>

#### Looping and random behavior

Four combinations for **non-continuous** multi-WAV sounds:

| Random | Looping | Behavior |
|--------|---------|----------|
| 1 | 1 | After each WAV + **Interval**, pick a **new random** WAV; repeats until **`SoundObjectStop()`** (or equivalent). |
| 1 | 0 | Pick **one** random WAV, play once, then **inactive** (can **`SoundObjectPlay()`** again). Handy with **`Active`** initially **0** for scripted triggers. |
| 0 | 1 | Play list **in order**, **Interval** between; wrap **forever** until scripted stop. |
| 0 | 0 | Play list **in order once**, then **deactivate**. Good for **`Active` = 0** + script trigger. |

---

### 2.2 Sound blueprint fields (Table 2.2)

Top-level **UTS** = [Table 2.1](#21-common-sound-fields-table-21) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `Comment` | CExoString | Designer comment. |
| `PaletteID` | BYTE | Sound palette tree node. |
| `TemplateResRef` | CResRef | Must match **`.uts`** filename (update if renamed outside toolset). |

---

### 2.3 Sound instance fields (Table 2.3)

GIT Sound instance = [Table 2.1](#21-common-sound-fields-table-21) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `GeneratedType` | BYTE | **0** = hand-placed. **1** = auto from area **Ambient Day/Night** ([Area](Bioware-Aurora-AreaFile) tables **3.2** / **3.3** — `AmbientSndDay` / `AmbientSndNight`). If **1**, instance may be **removed** when ambient sound changes. |
| `TemplateResRef` | CResRef | Source blueprint ResRef. |
| `XPosition` | FLOAT | Position in area. |
| `YPosition` | FLOAT | |
| `ZPosition` | FLOAT | |

---

### 2.4 Sound game instance fields (Table 2.4)

After the **game** saves GIT, add:

| Label | Type | Description |
|-------|------|-------------|
| `ObjectId` | DWORD | Engine object id. |
| `ActionList` | List | Actions. **StructID 0.** See **§6** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |
| `VarTable` | List | Script variables. **StructID 0.** See **§3** of [Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |

**`INVALID_OBJECT_ID`** = **`0x7F000000`**.

---

## 3. 2DA files referenced by sound fields

### 3.1 Priority groups (`prioritygroups.2da`)

**`Priority`** indexes this table. Row **order** and **count** are **engine-hardcoded** — do not add/remove/reorder rows casually.

#### Table 3.1.1: `prioritygroups.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `Label` | String | Programmer label. |
| `Priority` | Integer | Matches engine constants — row set is fixed. |
| `Volume` | Integer | **0–127**. |
| `MaxPlaying` | Integer | Max simultaneous sounds of this priority. |
| `Interrupt` | Integer | **0** = may interrupt; **1** = may not. |
| `FadeTime` | Integer | Fade-out **ms** when stopping. |
| `MaxVolumeDist` | Integer | For **placed** instances, **`MaxDistance`** overrides this. |
| `MinVolumeDist` | Integer | For **placed** instances, **`MinDistance`** overrides this. |
| `PlaybackVariance` | Float | Pitch variance (**octaves**, **0–1.0**). **Placed** instances: **`PitchVariation`** overrides. |

#### Table 3.1.2: Toolset sound priorities (typical rows)

| Row | Description | `Looping` | `Positional` |
|-----|-------------|-----------|--------------|
| 2 | Looping area-wide ambients | 1 | 0 |
| 3 | Looping positional ambients | 1 | 1 |
| 19 | Single-shot global | 0 | 0 |
| 20 | Single-shot positional | 0 | 1 |

Other **`prioritygroups`** rows are for **engine-generated** sounds.

---

### 3.2 Default values (`sounddefaultspos` / `sounddefaultstim`)

Sound **Wizard** defaults come from two 2DAs (row picked from wizard options).

#### Table 3.2.1: `sounddefaultspos.2da`

| Column | Type | Maps to default |
|--------|------|-----------------|
| `Label` | String | — |
| `RadiusInner` | Float | **`MinDistance`** |
| `RadiusOuter` | Float | **`MaxDistance`** |
| `RandomRngX` | Float | **`RandomRangeX`** |
| `RandomRngY` | Float | **`RandomRangeY`** |
| `Height` | Float | **`Elevation`** |

#### Table 3.2.2: `sounddefaultstim.2da`

| Column | Type | Maps to default |
|--------|------|-----------------|
| `Label` | String | — |
| `Looping` | Integer | **`Looping`** |
| `Continuous` | Integer | **`Continuous`** |
| `Random` | Integer | **`Random`** |
| `Interval` | Integer | **`Interval`** |
| `IntervalVar` | Integer | **`IntervalVrtn`** |
| `PitchVar` | Float | **`PitchVariation`** |
| `VolumeVar` | Float | **`VolumeVrtn`** |

---

## See also

| Resource | Notes |
|----------|--------|
| [GFF-UTS](GFF-UTS) | KotOR UTS |
| [GFF-File-Format](GFF-File-Format) | GFF overview |
| [WAV-File-Format](WAV-File-Format) | WAV assets |
| [GFF-GIT](GFF-GIT) | Sound instances in GIT |
| [KEY-File-Format](KEY-File-Format) | Resource resolution |

---

*Edition notes: Per-page headers removed. Typos from the extract: **Ggenerate** → described without typo; **InternalVrtn** → **`IntervalVrtn`**; **VolumVrtn** → **`VolumeVrtn`**; **lis t** → list; **inbetween** → in between. Continuous-mode ignore list uses **`RandomPosition`** (struct label). Section **§§2.2–2.4** match BioWare tables **2.2–2.4**; looping/random prose is a **subsection** under **§2.1**.*
