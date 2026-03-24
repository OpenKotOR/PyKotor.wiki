# Trigger (UTT) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
- [2. Trigger struct](#2-trigger-struct)
  - [2.1 Common trigger fields (Table 2.1)](#21-common-trigger-fields-table-21)
  - [2.2 Trigger blueprint fields (Table 2.2)](#22-trigger-blueprint-fields-table-22)
  - [2.3 Trigger instance fields](#23-trigger-instance-fields)
    - [2.3.1 Instance struct (Table 2.3.1)](#231-instance-struct-table-231)
    - [2.3.2 Point struct (Table 2.3.2)](#232-point-struct-table-232)
  - [2.4 Trigger game instance fields (Table 2.4)](#24-trigger-game-instance-fields-table-24)
- [3. 2DA files referenced by trigger fields](#3-2da-files-referenced-by-trigger-fields)
  - [3.1 Cursor (`cursors.2da`)](#31-cursor-cursors2da)
  - [3.2 Portrait (`portraits.2da` and related)](#32-portrait-portraits2da-and-related)
  - [3.3 Trap type (`traps.2da`)](#33-trap-type-traps2da)
- [4. Geometry rules for the point list](#4-geometry-rules-for-the-point-list)
  - [4.1 Minimum number of points](#41-minimum-number-of-points)
  - [4.2 Single inner surface](#42-single-inner-surface)
  - [4.3 No crossing lines](#43-no-crossing-lines)
  - [4.4 Leftmost point first](#44-leftmost-point-first)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Trigger Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/Trigger_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/Trigger_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../Trigger_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/Trigger_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; the **UTT / trigger struct matches KotOR**. Examples may mention NWN-specific UI or scripts; the **GFF fields** are the same.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Trigger format*

---

## 1. Introduction

A **trigger** is a set of vertices defining a region that players and creatures interact with. Common kinds include **area transitions** and **traps**.

Triggers use **[GFF](Bioware-Aurora-GFF)**.

- **Blueprint** — **`.utt`**, **`FileType`** **`"UTT "`**.
- **Instance** — **Trigger** struct inside the module **[GIT](GFF-File-Format#git-game-instance-template)**.

---

## 2. Trigger struct

The tables describe the **GFF struct** for a trigger. Some fields exist only on **instances** or only on **blueprints**. For **List** fields, tables give the **StructID** of list elements.

### 2.1 Common trigger fields (Table 2.1)

Fields present in **all** trigger structs. Some matter mainly for **area transitions**; others for **traps** — see each description.

| Label | Type | Description |
|-------|------|-------------|
| `AutoRemoveKey` | BYTE | **Unused.** Originally: area transition — **1** = remove key from user after use; **0** = keep key. |
| `Cursor` | BYTE | Index into **`cursors.2da`**. Mouseover cursor when **`OnClick`** is **non-empty**. **0** = none. Game uses it only if **`OnClick`** is set. Area transitions: toolset sets **1**; game **ignores** and uses cursor **1** anyway. See [§3.1](#31-cursor-cursors2da). |
| `DisarmDC` | BYTE | If **trap** (**`Type == 2`**): DC to disarm. Toolset range **1–250**. |
| `Faction` | DWORD | Faction ID — trap only affects creatures **hostile** to that faction. Index into the module’s **faction** list (see [FAC / factions](GFF-File-Format#fac-faction)). |
| `HighlightHeight` | FLOAT | If the trigger **highlights** in-game (blue transitions, red traps, green generic clickables): height **in metres** above ground for the highlight volume. |
| `KeyName` | CExoString | **Unused.** Originally: area transition — **tag** of item the creature must carry. |
| `LinkedTo` | CExoString | **Tag** of object this **area transition** links to. |
| `LinkedToFlags` | BYTE | **0** — no link. **1** — transition links to a **door**. **2** — transition links to a **waypoint**. |
| `LoadScreenID` | WORD | Index into **`loadscreens.2da`**. Loading screen when this transition moves the player to **another area**. **`0`** = use destination area default. See **§2.3** in the **Area** GFF documentation ([ARE](GFF-File-Format#are-area)). |
| `LocalizedName` | CExoLocString | Name in toolset **trigger** palette / properties. **Not** shown in-game. |
| `OnClick` | CResRef | **`OnClick`** script. If non-blank, toolset allows **`Cursor`** to be set. |
| `OnDisarm` | CResRef | **`OnDisarm`** (traps). |
| `OnTrapTriggered` | CResRef | **`OnTrapTriggered`**. |
| `PortraitId` | WORD | Index into **`portraits.2da`**. See [§3.2](#32-portrait-portraits2da-and-related). |
| `ScriptHeartbeat` | CResRef | **`OnHeartbeat`**. |
| `ScriptOnEnter` | CResRef | **`OnEnter`**. |
| `ScriptOnExit` | CResRef | **`OnExit`**. |
| `ScriptUserDefine` | CResRef | **`OnUserDefined`**. |
| `Tag` | CExoString | Trigger tag (≤ **32** characters). |
| `TemplateResRef` | CResRef | **Blueprint:** should match **`.utt`** filename. **Instance:** ResRef of source blueprint. |
| `TrapDetectable` | BYTE | **1** if trap can be detected, **0** if not. |
| `TrapDetectDC` | BYTE | DC to detect trap. Toolset **1–250**. |
| `TrapDisarmable` | BYTE | **1** if trap can be disarmed, **0** if not. |
| `TrapFlag` | BYTE | **1** = this trigger is a **trap**, **0** = not. |
| `TrapOneShot` | BYTE | **1** = trap removed after firing, **0** = not. |
| `TrapType` | BYTE | Index into **`traps.2da`** when trigger is a trap. See [§3.3](#33-trap-type-traps2da). |
| `Type` | INT | **0** = generic, **1** = area transition, **2** = trap. If **1**, **`LinkedToFlags`** must be **> 0**. If **2**, **`TrapFlag`** must be **1**. |

---

### 2.2 Trigger blueprint fields (Table 2.2)

The **top-level struct** in a **`.utt`** file contains [Table 2.1](#21-common-trigger-fields-table-21) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `Comment` | CExoString | Module designer comment. |
| `PaletteID` | BYTE | Palette tree node ID for this blueprint. |
| `TemplateResRef` | CResRef | Must match the **`.utt`** filename. Some tools validate this field rather than the file ResRef. If you rename the file outside the toolset, update this field. |

---

### 2.3 Trigger instance fields

#### 2.3.1 Instance struct (Table 2.3.1)

A **GIT** trigger instance (**Struct ID 1**) has [Table 2.1](#21-common-trigger-fields-table-21) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `Geometry` | List | Vertices (**[Point](#232-point-struct-table-232)** structs, **StructID 3**). Polygon: draw from first point through each next, then close to first. See [§4](#4-geometry-rules-for-the-point-list). |
| `TemplateResRef` | CResRef | ResRef of blueprint this instance was created from. |
| `XOrientation` | FLOAT | Trigger orientation. Should be **0** (with **`YOrientation`**). Non-zero may look wrong in toolset; **game ignores** orientation. |
| `YOrientation` | FLOAT | See **`XOrientation`**. |
| `XPosition` | FLOAT | World position **(x, y, z)** of the trigger in the area. |
| `YPosition` | FLOAT | See **`XPosition`**. |
| `ZPosition` | FLOAT | See **`XPosition`**. |

**Geometry** points are stored **relative** to the trigger’s position: world point = trigger **(XPosition, YPosition, ZPosition)** + **(PointX, PointY, PointZ)**. Example: trigger at **(10, 20, 30)** with a point **(0, 0, 0)** → world **(10, 20, 30)**; point **(1, 2, −10)** → **(11, 22, 20)**. No requirement that any vertex be at **(0, 0, 0)**.

#### 2.3.2 Point struct (Table 2.3.2)

**Struct ID 3** — one vertex.

| Label | Type | Description |
|-------|------|-------------|
| `PointX` | FLOAT | Local **x** (origin = owner trigger position). |
| `PointY` | FLOAT | Local **y**. |
| `PointZ` | FLOAT | Local **z**. |

---

### 2.4 Trigger game instance fields (Table 2.4)

After the **game** saves **GIT**, a trigger instance also has:

**`INVALID_OBJECT_ID`** = **`0x7F000000`** (hex).

| Label | Type | Description |
|-------|------|-------------|
| `ActionList` | List | Actions on this object. **StructID 0**. See **§6** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |
| `CreatorId` | DWORD | Creator **object ID**. Player-set traps → player’s ID. Toolset-placed triggers → **`INVALID_OBJECT_ID`**. |
| `ObjectId` | DWORD | Game **object ID** for this instance. |
| `VarTable` | List | Script variables. **StructID 0**. See **§3** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |

---

## 3. 2DA files referenced by trigger fields

### 3.1 Cursor (`cursors.2da`)

The **`Cursor`** field indexes **`cursors.2da`**. The toolset uses the table to offer cursors; the **game** uses a larger internal list. **`CursorID`** in the 2DA maps to that internal list.

#### Table 3.1: `cursors.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `Label` | String | Programmer label. |
| `ResRef` | String | **TGA** ResRef for toolset icon (game does not use for this path). |
| `CursorID` | Integer | Index in the **game’s** internal cursor list. |

#### Game cursor constants (`CursorID`)

| Constant | Value | Constant | Value |
|----------|-------|----------|-------|
| `MOUSECURSOR_DEFAULT` | 1 | `MOUSECURSOR_DEFAULT_DOWN` | 2 |
| `MOUSECURSOR_WALK` | 3 | `MOUSECURSOR_WALK_DOWN` | 4 |
| `MOUSECURSOR_NOWALK` | 5 | `MOUSECURSOR_NOWALK_DOWN` | 6 |
| `MOUSECURSOR_ATTACK` | 7 | `MOUSECURSOR_ATTACK_DOWN` | 8 |
| `MOUSECURSOR_NOATTACK` | 9 | `MOUSECURSOR_NOATTACK_DOWN` | 10 |
| `MOUSECURSOR_TALK` | 11 | `MOUSECURSOR_TALK_DOWN` | 12 |
| `MOUSECURSOR_NOTALK` | 13 | `MOUSECURSOR_NOTALK_DOWN` | 14 |
| `MOUSECURSOR_FOLLOW` | 15 | `MOUSECURSOR_FOLLOW_DOWN` | 16 |
| `MOUSECURSOR_EXAMINE` | 17 | `MOUSECURSOR_EXAMINE_DOWN` | 18 |
| `MOUSECURSOR_NOEXAMINE` | 19 | `MOUSECURSOR_NOEXAMINE_DOWN` | 20 |
| `MOUSECURSOR_TRANSITION` | 21 | `MOUSECURSOR_TRANSITION_DOWN` | 22 |
| `MOUSECURSOR_DOOR` | 23 | `MOUSECURSOR_DOOR_DOWN` | 24 |
| `MOUSECURSOR_USE` | 25 | `MOUSECURSOR_USE_DOWN` | 26 |
| `MOUSECURSOR_NOUSE` | 27 | `MOUSECURSOR_NOUSE_DOWN` | 28 |
| `MOUSECURSOR_MAGIC` | 29 | `MOUSECURSOR_MAGIC_DOWN` | 30 |
| `MOUSECURSOR_NOMAGIC` | 31 | `MOUSECURSOR_NOMAGIC_DOWN` | 32 |
| `MOUSECURSOR_DISARM` | 33 | `MOUSECURSOR_DISARM_DOWN` | 34 |
| `MOUSECURSOR_NODISARM` | 35 | `MOUSECURSOR_NODISARM_DOWN` | 36 |
| `MOUSECURSOR_ACTION` | 37 | `MOUSECURSOR_ACTION_DOWN` | 38 |
| `MOUSECURSOR_NOACTION` | 39 | `MOUSECURSOR_NOACTION_DOWN` | 40 |
| `MOUSECURSOR_LOCK` | 41 | `MOUSECURSOR_LOCK_DOWN` | 42 |
| `MOUSECURSOR_NOLOCK` | 43 | `MOUSECURSOR_NOLOCK_DOWN` | 44 |
| `MOUSECURSOR_PUSHPIN` | 45 | `MOUSECURSOR_PUSHPIN_DOWN` | 46 |
| `MOUSECURSOR_CREATE` | 47 | `MOUSECURSOR_CREATE_DOWN` | 48 |
| `MOUSECURSOR_NOCREATE` | 49 | `MOUSECURSOR_NOCREATE_DOWN` | 50 |
| `MOUSECURSOR_KILL` | 51 | `MOUSECURSOR_KILL_DOWN` | 52 |
| `MOUSECURSOR_NOKILL` | 53 | `MOUSECURSOR_NOKILL_DOWN` | 54 |
| `MOUSECURSOR_HEAL` | 55 | `MOUSECURSOR_HEAL_DOWN` | 56 |
| `MOUSECURSOR_NOHEAL` | 57 | `MOUSECURSOR_NOHEAL_DOWN` | 58 |
| `MOUSECURSOR_ARRUN00` | 59 | `MOUSECURSOR_ARRUN01` | 60 |
| `MOUSECURSOR_ARRUN02` | 61 | `MOUSECURSOR_ARRUN03` | 62 |
| `MOUSECURSOR_ARRUN04` | 63 | `MOUSECURSOR_ARRUN05` | 64 |
| `MOUSECURSOR_ARRUN06` | 65 | `MOUSECURSOR_ARRUN07` | 66 |
| `MOUSECURSOR_ARRUN08` | 67 | `MOUSECURSOR_ARRUN09` | 68 |
| `MOUSECURSOR_ARRUN10` | 69 | `MOUSECURSOR_ARRUN11` | 70 |
| `MOUSECURSOR_ARRUN12` | 71 | `MOUSECURSOR_ARRUN13` | 72 |
| `MOUSECURSOR_ARRUN14` | 73 | `MOUSECURSOR_ARRUN15` | 74 |
| `MOUSECURSOR_ARWALK00` | 75 | `MOUSECURSOR_ARWALK01` | 76 |
| `MOUSECURSOR_ARWALK02` | 77 | `MOUSECURSOR_ARWALK03` | 78 |
| `MOUSECURSOR_ARWALK04` | 79 | `MOUSECURSOR_ARWALK05` | 80 |
| `MOUSECURSOR_ARWALK06` | 81 | `MOUSECURSOR_ARWALK07` | 82 |
| `MOUSECURSOR_ARWALK08` | 83 | `MOUSECURSOR_ARWALK09` | 84 |
| `MOUSECURSOR_ARWALK10` | 85 | `MOUSECURSOR_ARWALK11` | 86 |
| `MOUSECURSOR_ARWALK12` | 87 | `MOUSECURSOR_ARWALK13` | 88 |
| `MOUSECURSOR_ARWALK14` | 89 | `MOUSECURSOR_ARWALK15` | 90 |
| `MOUSECURSOR_PICKUP` | 91 | `MOUSECURSOR_PICKUP_DOWN` | 92 |

---

### 3.2 Portrait (`portraits.2da` and related)

**`PortraitId`** indexes **`portraits.2da`**.

#### Table 3.2.1: `portraits.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `BaseResRef` | String | Base **TGA** ResRef; actual ResRef depends on size (prepend **`po_`**, append suffix letter). |
| `Sex` | Integer | Index into **`gender.2da`**. |
| `Race` | Integer | Index into **`racialtypes.2da`**, or **`****`** for door / placeable portraits. |
| `InanimateType` | Integer | Index into **`placeabletypes.2da`**, or **`****`** for creatures. |
| `Plot` | Integer | **0** = normal; **1** = plot portrait (toolset “Plot Characters” filter). |
| `LowGore` | String | Alternate **`BaseResRef`** when violence is low. |

**Size suffixes** (after **`po_` + BaseResRef**):

| Suffix | Size | Typical use |
|--------|------|-------------|
| **h** | 256×512 | Character creation portrait picker |
| **l** | 128×256 | Character record |
| **m** | 64×128 | Radial menu, conversation, examine, upper-right player portrait |
| **s** | 32×64 | Party portraits (side GUI) |
| **t** | 16×32 | Chat, text bubbles (full bubble mode) |

**`gender.2da`** — **`NAME`** StrRef, **`GENDER`** letter, **`GRAPHIC`** (unused), **`CONSTANT`** for scripts/toolset.

**`racialtypes.2da`** — see Table 3.2.3. Character creation: race should be **player-selectable** (**`PlayerRace`**). Toolset race filter uses **`Name`** StrRef.

**`placeabletypes.2da`** — toolset **InanimateType** filter uses **`StrRef`**.

#### Table 3.2.3: `racialtypes.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `Label` | String | Programmer label. |
| `Abrev` | String | Two-letter abbreviation (legacy toolset). |
| `Name` | Integer | StrRef — singular capitalized (“Dwarf”, “Elf”). |
| `ConverName` | Integer | StrRef — `<Race>` style (“Dwarven”, “Elven”). |
| `ConverNameLower` | Integer | StrRef — `<race>` style (“dwarven”, “elven”). |
| `NamePlural` | Integer | StrRef — plural (“Dwarves”, “Elves”). |
| `Description` | Integer | StrRef — character creation description. |
| `Appearance` | Integer | Index into **`appearance.2da`** (default look). |
| `StrAdjust` … `ConAdjust` | Integer | Racial ability adjustments (saved scores are generally **before** adjustment). |
| `Endurance` | Integer | Unused. |
| `Favored` | Integer | Index into **`classes.2da`** (favored class). |
| `FeatsTable` | String | ResRef of 2DA listing automatic feats. |
| `Biography` | Integer | StrRef — default PC biography. |
| `PlayerRace` | Integer | **1** = selectable in character creation, **0** = not. |
| `Constant` | String | Script identifier (Script Wizard). |
| `Age` | Integer | Default age in character creation. |
| `ToolsetDefaultClass` | Integer | Index into **`classes.2da`** (Creature Wizard default). |
| `CRModifier` | Float | Multiplier for toolset CR. |

#### Table 3.2.4: `placeabletypes.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `Label` | String | Programmer label. |
| `StrRef` | Integer | StrRef shown to user. |

---

### 3.3 Trap type (`traps.2da`)

**`TrapType`** indexes **`traps.2da`**.

#### Table 3.3: `traps.2da` columns

| Column | Type | Description |
|--------|------|-------------|
| `Label` | String | Programmer label. |
| `TrapScript` | String | ResRef run when trap fires. |
| `SetDC` | Integer | DC (**Set Traps**) to **set** this trap type. |
| `DetectDCMod` | Integer | Added to detector’s roll → **detect** DC when set by a player. |
| `DisarmDCMod` | Integer | Added to disarmer’s roll → **disarm** DC when set by a player. |
| `TrapName` | Integer | StrRef — in-game examine + toolset trap type name. |
| `ResRef` | String | **UTT** / trap-kit **item** blueprint ResRef (recovery adds this item). |
| `IconResRef` | String | **TGA** icon when trap is examined. |

---

## 4. Geometry rules for the point list

The **Geometry** list defines the trigger polygon **in the XY plane** for the rules below (**Z** is ignored for “inside” / crossing tests).

### 4.1 Minimum number of points

At least **three** points so the polygon has area.

### 4.2 Single inner surface

Only one **inside** region. A **figure-eight** outline is invalid; the toolset reduces it to one lobe (upper or lower). Vertex **order** in the PDF figures shows **user draw order** vs **toolset-normalized order**.

### 4.3 No crossing lines

Edges must not cross. A **pentagram** draw order is converted to a **10-vertex** star with a single non-crossing interior (PDF **Figures 4.3a–4.3b**). **Coincident** vertices are allowed (PDF **Figure 4.3c**): shared endpoints are **not** treated as crossing, though exact coincidence is hard to paint in the toolset.

### 4.4 Leftmost point first

**Convention:** first point is the one with **smallest X**; ties break by **first drawn**. Toolset and game still load other orderings; this is **not** a hard requirement.

---

## See also

- [GFF-UTT](GFF-UTT) — KotOR field-oriented UTT notes  
- [GFF-File-Format](GFF-File-Format) — GFF types and **[UTT](GFF-File-Format#utt-trigger)** / **[GIT](GFF-File-Format#git-game-instance-template)**  
- [Bioware-Aurora-GFF](Bioware-Aurora-GFF) — GFF specification  
- [NSS-File-Format](NSS-File-Format) — Trigger scripts  
- [KEY-File-Format](KEY-File-Format) — Resource resolution  

---

*Edition notes: Per-page BioWare letterheads and “Page N” breaks removed. **`Faction.fac`** wording aligned with [FAC](GFF-File-Format#fac-faction). **`INVALID_OBJECT_ID`** normalized to **`0x7F000000`** (PDF used **`0x7f000000`**). Original **§2.2** said blueprint lives in a **UTW** file — corrected to **UTT** (UTW is waypoint). Typo fixes: **desription** → description (source table intro); **pentragram** → pentagram; **plaeable** → placeable; **ingame** → in-game where edited; **own,much** → own, much. Replaced broken **`GFF-GIT`** wiki link with **[GIT](GFF-File-Format#git-game-instance-template)**.*
