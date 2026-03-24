# Waypoint (UTW) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
- [2. Waypoint struct](#2-waypoint-struct)
  - [2.1 Toolset waypoint fields](#21-toolset-waypoint-fields)
    - [2.1.1 Common waypoint fields (Table 2.1.1.1)](#211-common-waypoint-fields-table-2111)
    - [2.1.1.2 `waypoint.2da` columns](#2112-waypoint2da-columns)
    - [2.1.2 Waypoint blueprint fields (Table 2.1.2)](#212-waypoint-blueprint-fields-table-212)
    - [2.1.3 Waypoint instance fields (Table 2.1.3)](#213-waypoint-instance-fields-table-213)
  - [2.2 Game waypoint fields (Table 2.2)](#22-game-waypoint-fields-table-22)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Waypoint Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/Waypoint_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/Waypoint_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../Waypoint_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/Waypoint_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; the **UTW / waypoint struct matches KotOR**. Examples may mention NWN-specific UI; the **GFF fields** are the same.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Waypoint format*

---

## 1. Introduction

A **waypoint** is a simple object for **scripting** and **map notes**.

Waypoints use **[GFF](Bioware-Aurora-GFF)**.

- **Blueprint** — **`.utw`**, **`FileType`** **`"UTW "`**.
- **Instance** — **Waypoint** struct in the module **[GIT](GFF-File-Format#git-game-instance-template)**.

---

## 2. Waypoint struct

Some fields are **blueprint-only** or **instance-only**. **List** elements note **StructID** where specified.

### 2.1 Toolset waypoint fields

#### 2.1.1 Common waypoint fields (Table 2.1.1.1)

Present in **all** waypoint structs (blueprint and instance).

| Label | Type | Description |
|-------|------|-------------|
| `Appearance` | BYTE | Index into **`waypoint.2da`**. **Toolset-only** model in the area viewer; **no** in-game effect. See [§2.1.1.2](#2112-waypoint2da-columns). |
| `Description` | CExoLocString | Localized description; **toolset only**. |
| `HasMapNote` | BYTE | **1** = waypoint has a map note; **0** = not. If **0**, toolset still stores **`MapNote`** / **`MapNoteEnabled`** but greys out “Map Note Text” / “Map Note Enabled”. |
| `LinkedTo` | CExoString | Tag of linked object. **Unused**; **always blank**. |
| `LocalizedName` | CExoLocString | Name in the **Waypoint** palette. |
| `MapNote` | CExoLocString | Text shown **in-game** when the user mouses over the waypoint on the **minimap**. |
| `MapNoteEnabled` | BYTE | **1** = map note **visible** on minimap in-game; **0** = hidden. |
| `Tag` | CExoString | Waypoint tag (≤ **32** characters). |

#### 2.1.1.2 `waypoint.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `LABEL` | String | Programmer label. |
| `RESREF` | String | **MDL** ResRef for the waypoint model in the toolset area viewer. |
| `STRREF` | Integer | **StrRef** for the appearance dropdown text in **Waypoint Properties**. |

---

#### 2.1.2 Waypoint blueprint fields (Table 2.1.2)

The **top-level struct** in a **`.utw`** file contains [Table 2.1.1.1](#211-common-waypoint-fields-table-2111) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `Comment` | CExoString | Module designer comment. |
| `PaletteID` | BYTE | Palette tree node ID for this blueprint. |
| `TemplateResRef` | CResRef | Must match the **`.utw`** filename. Some tools validate this field rather than the file ResRef. If you rename the file outside the toolset, update this field. |

---

#### 2.1.3 Waypoint instance fields (Table 2.1.3)

A **GIT** waypoint instance (**StructID 5**) has [Table 2.1.1.1](#211-common-waypoint-fields-table-2111) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `TemplateResRef` | CResRef | ResRef of the blueprint this instance was created from. |
| `XOrientation` | FLOAT | **X** and **Y** components of a **unit** vector along the waypoint’s facing direction — i.e. **cos θ** and **sin θ** for bearing **θ** in the **XY** plane, **counterclockwise** from **+X**. |
| `YOrientation` | FLOAT | See **`XOrientation`**. |
| `XPosition` | FLOAT | World **(x, y, z)** of the waypoint in the area. |
| `YPosition` | FLOAT | See **`XPosition`**. |
| `ZPosition` | FLOAT | See **`XPosition`**. |

---

### 2.2 Game waypoint fields (Table 2.2)

Used **only** after the **game** saves **GIT** — not required for the toolset. Editing these fields manually can **corrupt** saves.

After a save, the waypoint instance has [§2.1.1](#211-common-waypoint-fields-table-2111) and [§2.1.3](#213-waypoint-instance-fields-table-213) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `ActionList` | List | Actions on this object. **StructID 0**. See **§6** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |
| `ObjectId` | DWORD | Game **object ID** for this instance. |
| `VarTable` | List | Script variables. **StructID 0**. See **§3** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |

---

## See also

- [GFF-File-Format — UTW (waypoint)](GFF-File-Format#utw-waypoint) — KotOR-oriented summary in the main GFF page  
- [GFF-File-Format — GIT](GFF-File-Format#git-game-instance-template) — Instance placement  
- [GFF-File-Format — PTH (path)](GFF-File-Format#pth-path) — Path / waypoint routes  
- [Bioware-Aurora-GFF](Bioware-Aurora-GFF) — GFF specification  
- [KEY-File-Format](KEY-File-Format) — Resource resolution  

---

*Edition notes: Per-page BioWare letterheads and “Page N” breaks removed. **“within the a module's”** → **the module’s**. **“See See Section 6”** → single **See**. **ingame** → **in-game** where edited. Replaced **`GFF-GIT`** / missing **`GFF-UTW`** / **`GFF-PTH`** wiki targets with working **[GFF-File-Format](GFF-File-Format)** section anchors.*
