# ITP (palette) file format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
- [2. Blueprint palettes](#2-blueprint-palettes)
  - [2.1 Overview: node types](#21-overview-node-types)
  - [2.2 Skeleton blueprint palettes](#22-skeleton-blueprint-palettes)
  - [2.3 Standard blueprint palettes](#23-standard-blueprint-palettes)
  - [2.4 Custom blueprint palettes](#24-custom-blueprint-palettes)
- [3. Tileset palettes](#3-tileset-palettes)
  - [3.1 Skeleton tileset palettes](#31-skeleton-tileset-palettes)
  - [3.2 Standard tileset palettes](#32-standard-tileset-palettes)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Palette/ITP Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/PaletteITP_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/PaletteITP_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../PaletteITP_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/PaletteITP_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; the **ITP (palette) GFF layout matches KotOR**. DM Client / NWN toolset wording still illustrates behavior.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — ITP (palette)*

---

## 1. Introduction

An **ITP** file defines a **palette**: a tree of paintable **tiles** or **object blueprints** in the toolset, or spawnable blueprints in the **DM Client**.

Palettes use **[GFF](Bioware-Aurora-GFF)**. **`FileType`** in the GFF header is **`"ITP "`**.

---

## 2. Blueprint palettes

### 2.1 Overview: node types

Blueprint palettes drive toolset tree views (paint blueprints, **Assign Palette Category**, **Select Category**, etc.).

| Node kind | Role |
|-----------|------|
| **Blueprint** | Leaf tied to one blueprint. Toolset: paint instances. DM: spawn. Right-click maintenance in toolset. **No children.** Standard palettes have many; new custom palettes often **zero**. |
| **Non-blueprint** | Branching structure only; **not** toolset-editable. Children may be blueprints or other non-blueprints. |
| **Category** | Parent of **only** blueprint children. **Select Category** may pick **Category** nodes only. |
| **Branch** | Parent of **Category** or **Branch** nodes — **never** blueprints directly. |

### 2.2 Skeleton blueprint palettes

A **skeleton** blueprint palette has **no** blueprint nodes — only **category / branch** structure. One skeleton per blueprint **resource type**. Toolset uses them for **New Blueprint** wizards and **Select Category**.

**Recognized skeleton files**

| File | Type |
|------|------|
| `creaturepal.itp` | Creature |
| `doorpal.itp` | Door |
| `encounterpal.itp` | Encounter |
| `itempal.itp` | Item |
| `placeablepal.itp` | Placeable |
| `soundpal.itp` | Sound |
| `storepal.itp` | Store |
| `triggerpal.itp` | Trigger |
| `waypointpal.itp` | Waypoint |

**Example tree (Figure 2.2)** — conceptual:

```text
MAIN
├── Armor (Branch)
├── Weapons (Branch)
│   └── Bladed (Branch)
│       ├── Daggers (Category)
│       ├── Heavy (Category)
│       ├── Helmets (Category)
│       ├── Swords (Category)
│       ├── Miscellaneous (Category)
│       └── Bows (Category)
```

Skeleton palettes are **not** toolset-edited; they are **hand-edited** (e.g. GFF editor). Some fields exist **only for editors** and do not affect toolset runtime behavior.

#### Table 2.2.1: Top-level struct — skeleton blueprint palette

| Label | Type | Description |
|-------|------|-------------|
| `MAIN` | List | **TreeNode** structs, **StructID 1** — Branches or Categories. |
| `NEXT_USEABLE_ID` | BYTE | Editor convenience: next **Palette Node ID** to assign when adding a category; increment after use. |
| `RESTYPE` | WORD | **ResType** to scan when building the **standard** palette from this skeleton ([§2.3](#23-standard-blueprint-palettes)). ResType list: [Key/BIF §1.3](Bioware-Aurora-KeyBIF#table-131-resource-types). |

#### Table 2.2.2a: TreeNode (shared)

| Label | Type | Description |
|-------|------|-------------|
| `DELETE_ME` | CExoString | Editor-only readable label; should match TLK text for **`STRREF`**. |
| `STRREF` | DWORD | Display StrRef for this node. |
| `TYPE` | BYTE | Optional. If **omitted**, toolset **always** shows the node. If set, see [Table 2.2.3](#table-223-treenode-types). |

#### Table 2.2.2b: TreeNode — Branch *(extends Table 2.2.2a)*

| Label | Type | Description |
|-------|------|-------------|
| `LIST` | List | Child **TreeNode** structs, **StructID 1** — each child is **Branch** or **Category**. |

#### Table 2.2.2c: TreeNode — palette Category *(extends Table 2.2.2a)*

| Label | Type | Description |
|-------|------|-------------|
| `ID` | BYTE | **Palette Node ID** (matches blueprint **`PaletteID`**). |

#### Table 2.2.3: TreeNode `TYPE` values

| Value | Name | Description |
|-------|------|-------------|
| 0 | `DISPLAY_IF_NOT_EMPTY` | Shown only if it has **child** nodes. |
| 1 | `NWPALETTE_DISPLAY_NEVER` | Never shown in toolset. |
| 2 | `NWPALETTE_DISPLAY_CUSTOM` | Shown only in: (1) a **custom** blueprint palette, (2) skeleton when **creating** a blueprint, or (3) skeleton when choosing category for a **custom** blueprint. |

---

### 2.3 Standard blueprint palettes

A **standard** palette lists **all** blueprints of that type in **global** resources (BIF + override). Toolset **does not** edit these files.

**Files:** `creaturepalstd.itp`, `doorpalstd.itp`, `encounterpalstd.itp`, `itempalstd.itp`, `placeablepalstd.itp`, `soundpalstd.itp`, `storepalstd.itp`, `triggerpalstd.itp`, `waypointpalstd.itp`.

**Generation from skeleton**

1. Remove all nodes with **`TYPE`** **1** or **2** ([Table 2.2.3](#table-223-treenode-types)).
2. Remove all **`DELETE_ME`** fields. **Exception:** if **`STRREF`** is **`0xFFFFFFFF`**, rename **`DELETE_ME`** → **`NAME`** and remove **`STRREF`**.
3. Remove **`NEXT_USEABLE_ID`** from the top-level struct.
4. Read **`RESTYPE`** from top level, then remove **`RESTYPE`**.
5. Enumerate **standard** resources (BIF + override) with that **ResType**.
6. For each resource: open blueprint, read top-level **`PaletteID`** (**BYTE**).
7. Find **Category** with matching **`ID`**. Ensure it has **`LIST`**; append a **Blueprint** **TreeNode** ([Table 2.3.3a](#table-233a-treenode-blueprint)).
8. **Display name:** if localized name has **embedded** text for the user language, set **`NAME`** on the blueprint node; else set **`STRREF`** from the localized name field. Which GFF field is the “name” depends on type — [Table 2.3.4](#table-234-localized-name-field-by-restype).
9. Set **`RESREF`**. For **creature** palette, add **CR** / **Faction** ([Table 2.3.3b](#table-233b-treenode-creature)).
10. Repeat steps 6–9 for every blueprint found in step 5.
11. Remove nodes with **`TYPE` = 0** that have **no** children; if a node remains, strip its **`TYPE`** field.

**Example (Figure 2.3)** — after generation, blueprint leaves appear under categories (e.g. “Full Plate +4”, “Top”, “Rags” under the sample structure).

#### Table 2.3.1: Top-level struct — standard blueprint palette

| Label | Type | Description |
|-------|------|-------------|
| `MAIN` | List | **TreeNode** structs, **StructID 0**. |

#### Table 2.3.2a: TreeNode — standard (base)

| Label | Type | Description |
|-------|------|-------------|
| `NAME` | CExoString | Display text (**mutually exclusive** with **`STRREF`** in practice — see below). |
| `STRREF` | DWORD | Display StrRef (**mutually exclusive** with **`NAME`** — see child tables). |

#### Table 2.3.2b: TreeNode — Branch *(extends 2.3.2a)*

| Label | Type | Description |
|-------|------|-------------|
| `LIST` | List | Child **Branch** or **Category** nodes (convention: not mixed in practice). |
| `STRREF` | DWORD | Label for branch; **`NAME`** ignored if present. |

#### Table 2.3.2c: TreeNode — Category *(extends 2.3.2a)*

| Label | Type | Description |
|-------|------|-------------|
| `LIST` | List | **Blueprint** child nodes. |
| `ID` | BYTE | Palette category ID. |
| `STRREF` | DWORD | Label; **`NAME`** ignored if present. |

#### Table 2.3.3a: TreeNode — Blueprint

| Label | Type | Description |
|-------|------|-------------|
| `NAME` | CExoString | Display (only one of **`NAME`** / **`STRREF`** should be used; **`STRREF` wins** if both set). |
| `STRREF` | DWORD | Display StrRef. |
| `RESREF` | CResRef | Blueprint ResRef. |

#### Table 2.3.3b: TreeNode — Creature *(extends Blueprint)*

| Label | Type | Description |
|-------|------|-------------|
| `CR` | FLOAT | Challenge rating. |
| `FACTION` | CExoString | Faction name. |

#### Table 2.3.4: Localized “name” field by ResType

| ResType | File | Blueprint | LocName source field |
|---------|------|-----------|----------------------|
| 2025 | UTI | Item | `LocalizedName` |
| 2027 | UTC | Creature | `FirstName` |
| 2032 | UTT | Trigger | `LocalizedName` |
| 2035 | UTS | Sound | `LocName` |
| 2040 | UTE | Encounter | `LocalizedName` |
| 2042 | UTD | Door | `LocName` |
| 2044 | UTP | Placeable | `LocName` |
| 2051 | UTM | Store | `LocName` |
| 2058 | UTW | Waypoint | `LocalizedName` |

---

### 2.4 Custom blueprint palettes

**Per-module** blueprints: `creaturepalcus.itp`, `doorpalcus.itp`, … (same basename pattern as skeleton, **`cus`** suffix).

- Same **GFF shape** as **standard** palettes.
- Blueprints come from **the module**, not global BIF/override scan.
- Includes **Category** nodes that were **`TYPE` = 2** in the skeleton; **standard** palettes **omit** those.

---

## 3. Tileset palettes

### 3.1 Skeleton tileset palettes

Framework for generating a **full** tileset palette; **not** shown in toolset or game. Only **`TILESETRESREF`** on the top-level struct differs between skeletons.

**Example tree (Figure 3.1.1)**

```text
MAIN
├── Terrain (Category)
├── Groups (Category)
└── Features (Category)
```

**Shipped examples** (ResRef matches `.set`): `tcn01pal.itp` → `"tcn01"`, `tdc01pal.itp`, `tde01pal.itp`, `tdm01pal.itp`, `tds01pal.itp`, `tic01pal.itp`, `tin01pal.itp`, `tms01pal.itp`, `ttf01pal.itp`, `ttr01pal.itp`.

**TilePaletteGen** uses a single `skeletontilepalette.itp` and **ignores** **`TILESETRESREF`**, taking the set from the CLI argument instead.

#### Table 3.1.1: Top-level struct — skeleton **tileset** palette

| Label | Type | Description |
|-------|------|-------------|
| `MAIN` | List | **Category** **TreeNode** structs, **StructID 1**. |
| `NEXT_USEABLE_ID` | BYTE | Always **3** in shipped skeletons. |
| `RESTYPE` | WORD | Always **2013** (`.set` / tileset). |
| `TILESETRESREF` | CResRef | ResRef of the **`.set`** file — **only** field that varies between skeleton tileset palettes. |

> *PDF table title said “Skeleton **Blueprint** Palette”; corrected to **tileset**.*

#### Table 3.1.2: TreeNode — Category (skeleton tileset)

| Label | Type | Description |
|-------|------|-------------|
| `DELETE_ME` | CExoString | Editor convenience; should match **`STRREF`** text. |
| `ID` | BYTE | **0** = features, **1** = groups, **2** = terrain. |
| `STRREF` | DWORD | Display StrRef. |

---

### 3.2 Standard tileset palettes

Completed palette: all **groups**, **features**, **terrain**, **crossers** from a **`.set`**. Naming: **`<tilesetresref>palstd.itp`** (e.g. `tcn01.set` → `tcn01palstd.itp`).

**Example (Figure 3.2)** — features/groups/terrain with sample leaves (e.g. Ant Hill, Cave, Barn, Grass, Road, Stream).

#### Table 3.2.1: Top-level struct — standard tileset palette

| Label | Type | Description |
|-------|------|-------------|
| `MAIN` | List | **Category** **TreeNode** structs, **StructID 1**. |

> *PDF title again said “Skeleton Blueprint”; corrected.*

#### Table 3.2.2: TreeNode — Category (standard tileset)

| Label | Type | Description |
|-------|------|-------------|
| `ID` | BYTE | **0** features, **1** groups, **2** terrain. |
| `LIST` | List | **Leaf** **TreeNode** children. |
| `STRREF` | DWORD | Display StrRef. **`NAME`** is **ignored** for categories. |

#### Table 3.2.3: TreeNode — Leaf

| Label | Type | Description |
|-------|------|-------------|
| `NAME` | CExoString | Display (`STRREF` overrides if both set). |
| `RESREF` | CResRef | Meaning depends on parent **`ID`**: **0** (features) = feature tile **MDL** ResRef; **1** (groups) = first tile’s MDL in the **group**; **2** (terrain) = **terrain/crosser name** (lower case), matched case-insensitively to `.set`, plus specials **`eraser`** / **`raiselower`**. |
| `STRREF` | DWORD | Display StrRef (`STRREF` overrides **`NAME`** if both). |

**Features / Groups**

- **`STRREF`** = tilegroup StrRef (`[GROUP*]` in `.set`).
- **`RESREF`** = **`Tile0`** model ResRef for that group.
- **Features** = single-tile groups; **Groups** = multi-tile groups. **Each group should use a different `Tile0`**, or the toolset may always pick the first matching group.

**Terrain**

- **`STRREF`** = terrain/crosser StrRef (`[TERRAIN*]` / `[CROSSER*]`).
- **`RESREF`** = **`Name`** from that section, **lower case**. Terrain list is checked **before** crossers.
- Do **not** name real terrain/crosser **`eraser`** or **`raiselower`** — reserved.

#### Table 3.2.4: Special terrain nodes

| Kind | `RESREF` | `STRREF` | Notes |
|------|----------|----------|--------|
| Eraser | `eraser` | 63291 | Paints **default** terrain (`[GENERAL]` **Default** in `.set`). Always present. |
| Raise/Lower | `raiselower` | 63292 | Only if tileset has **height transitions** (`HasHeightTransition` in `[GENERAL]`). |

---

## See also

| Resource | Notes |
|----------|--------|
| [GFF-File-Format](GFF-File-Format) | KotOR GFF overview |
| [Bioware-Aurora-GFF](Bioware-Aurora-GFF) | Aurora GFF spec |
| [Bioware-Aurora-KeyBIF](Bioware-Aurora-KeyBIF) | ResType table (§1.3) |
| [KEY-File-Format](KEY-File-Format) | Resolution order |
| [TSLPatcher-GFFList-Syntax](TSLPatcher-GFFList-Syntax) | Patching GFF |

---

*Edition notes: Per-page headers removed. PDF **Table 3.1.1** / **3.2.1** titles incorrectly read “Skeleton **Blueprint** Palette” for **tileset** sections — retitled here. **`TILESETRESREF`** description had duplicate “between between” → single “between”. Mangled line breaks around **`Struct ID 1`** in **`MAIN`** list descriptions are merged. Figure typo “Ant HIll” → “Ant Hill” in prose.*
