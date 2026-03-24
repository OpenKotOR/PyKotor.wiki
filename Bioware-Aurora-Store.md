# Store (UTM) format — BioWare Aurora Engine

*Official BioWare Aurora documentation (archived extract).*

---

## Table of contents

- [About this document](#about-this-document)
- [1. Introduction](#1-introduction)
  - [1.1 Overview](#11-overview)
- [2. Store struct](#2-store-struct)
  - [2.1 Common store fields](#21-common-store-fields)
    - [2.1.1 Fields in all stores (Table 2.1.1)](#211-fields-in-all-stores-table-211)
    - [2.1.2 StoreContainer StructIDs (Table 2.1.2)](#212-storecontainer-structids-table-212)
    - [2.1.3 StoreContainer fields (Table 2.1.3)](#213-storecontainer-fields-table-213)
    - [2.1.4 Store InventoryObject extras (Table 2.1.4)](#214-store-inventoryobject-extras-table-214)
    - [2.1.5 StoreBaseItem (Table 2.1.5)](#215-storebaseitem-table-215)
  - [2.2 Store blueprint fields (Table 2.2)](#22-store-blueprint-fields-table-22)
  - [2.3 Store instance fields (Table 2.3)](#23-store-instance-fields-table-23)
  - [2.4 Store game instance fields (Table 2.4)](#24-store-game-instance-fields-table-24)
- [See also](#see-also)

---

## About this document

**Source:** Official BioWare Aurora Engine Store Format PDF, archived in [`vendor/xoreos-docs/specs/bioware/Store_Format.pdf`](https://github.com/xoreos/xoreos-docs/blob/master/specs/bioware/Store_Format.pdf) (mirror: [`th3w1zard1/xoreos-docs/.../Store_Format.pdf`](https://github.com/th3w1zard1/xoreos-docs/blob/master/specs/bioware/Store_Format.pdf)). Originally published on `nwn.bioware.com`.

> **Note:** Written for **Neverwinter Nights**; the **UTM / store struct matches KotOR**. NWN-specific scripting names still apply to the same fields.

*BioWare Corp. · [bioware.com](http://www.bioware.com) · BioWare Aurora Engine — Store format*

---

## 1. Introduction

### 1.1 Overview

A **store** trades **items** and **gold** with the player. It holds inventory, **buy/sell** markups, and rules for **stolen** goods. Merchants buy any item **except** **plot** items.

Uses **[GFF](Bioware-Aurora-GFF)**.

- **Blueprint** — **`.utm`**, **`FileType`** **`"UTM "`**.
- **Instance** — **Store** struct in the area **GIT**.

---

## 2. Store struct

Some fields are **blueprint-only** or **instance-only**. **List** elements note **StructID** where specified.

### 2.1 Common store fields

#### 2.1.1 Fields in all stores (Table 2.1.1)

| Label | Type | Description |
|-------|------|-------------|
| `BlackMarket` | BYTE | **1** = **black market** — will **buy stolen** items. **0** = normal — **refuses** stolen items. |
| `BM_MarkDown` | INT | If black market: buy price for **stolen** goods = this **%** of normal value. |
| `IdentifyPrice` | INT | **−1** = store does not identify. **≥ 0** = price per identify. |
| `LocName` | CExoLocString | Store name in toolset palette / properties and in-game when identified. |
| `MarkDown` | INT | Sell **markdown** % — price **from** store = item value × this % (often **≥ 100**). |
| `MarkUp` | INT | Buy **markup** % — price **to** store when player sells = value × this % (often **≤ 100**). |
| `MaxBuyPrice` | INT | **−1** = no per-item cap. **≥ 0** = max the store pays for **one** item. |
| `OnOpenStore` | CResRef | `OnOpenStore` script (open with **`OpenStore()`** in NWScript). |
| `OnStoreClosed` | CResRef | `OnStoreClosed` script. |
| `ResRef` | CResRef | **Blueprint:** should match **`.utm`** filename. **Instance:** source blueprint ResRef. |
| `StoreGold` | INT | **−1** = **infinite** gold for purchases from players. **≥ 0** = current gold (buying from player decreases it; selling to player increases). Cannot buy what it cannot afford. |
| `StoreList` | List | **[StoreContainer](#213-storecontainer-fields-table-213)** children — see [Tables 2.1.2–2.1.3](#212-storecontainer-structids-table-212). |
| `WillNotBuy` | List | **[StoreBaseItem](#215-storebaseitem-table-215)** structs (**StructID `0x17E4D`**). Store **refuses** these **base item types**. If this list is **non-empty**, **`WillOnlyBuy`** is **ignored** (treated empty). |
| `WillOnlyBuy` | List | **StoreBaseItem** (**`0x17E4D`**). If **`WillNotBuy`** is **empty**, only these base types are purchased; otherwise ignore / keep empty. |
| `Tag` | CExoString | Store tag (≤ **32** characters). |

**`StoreList`** — sale stock: each **[StoreContainer](#213-storecontainer-fields-table-213)** holds **[InventoryObject](Bioware-Aurora-Item#3-inventoryobject-struct)** entries (blueprint vs instance per [Item §3](Bioware-Aurora-Item#3-inventoryobject-struct)). **`baseitems.2da`** **`StorePanel`** picks the container **StructID** when items are added in toolset or sold in-game.

#### 2.1.2 StoreContainer StructIDs (Table 2.1.2)

| StructID | Category |
|----------|----------|
| 0 | Armor |
| 1 | Miscellaneous |
| 2 | Potions |
| 3 | Rings |
| 4 | Weapons |

#### 2.1.3 StoreContainer fields (Table 2.1.3)

| Label | Type | Description |
|-------|------|-------------|
| `ItemList` | List | **InventoryObject** blueprints or instances ([Item format](Bioware-Aurora-Item)); each element **StructID = its index** in the list. |

#### 2.1.4 Store InventoryObject extras (Table 2.1.4)

Optional fields on **InventoryObjects** inside a store (any **StructID**):

| Label | Type | Description |
|-------|------|-------------|
| `Infinite` | BYTE | **1** = **infinite** stock (always available). **0** or **absent** = item **removed** from stock after purchase. |

#### 2.1.5 StoreBaseItem (Table 2.1.5)

**StructID `0x17E4D`**

| Label | Type | Description |
|-------|------|-------------|
| `BaseItem` | INT | Row in **`baseitems.2da`**. |

**`WillNotBuy` vs `WillOnlyBuy`**

| `WillNotBuy` | Effect |
|---------------|--------|
| Has entries | Store **never** buys base types listed; **`WillOnlyBuy`** unused. |
| Empty | Use **`WillOnlyBuy`**: if it has entries, store buys **only** those base types; if also empty, **no** buy-type restriction from these lists. |

---

### 2.2 Store blueprint fields (Table 2.2)

Top-level **UTM** = [Table 2.1.1](#211-fields-in-all-stores-table-211) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `Comment` | CExoString | Designer comment. |
| `ID` | BYTE | **Store** palette tree node ID. |
| `ResRef` | CResRef | Must match **`.utm`** filename; update if renamed outside toolset. |

---

### 2.3 Store instance fields (Table 2.3)

GIT store instance = [Table 2.1.1](#211-fields-in-all-stores-table-211) **plus**:

| Label | Type | Description |
|-------|------|-------------|
| `TemplateResRef` | CResRef | Source blueprint ResRef. |
| `XOrientation` | FLOAT | Orientation (XY unit vector). |
| `YOrientation` | FLOAT | |
| `XPosition` | FLOAT | Position in area. |
| `YPosition` | FLOAT | |
| `ZPosition` | FLOAT | |

---

### 2.4 Store game instance fields (Table 2.4)

After the **game** saves GIT, the store instance also has:

| Label | Type | Description |
|-------|------|-------------|
| `ObjectId` | DWORD | Engine object ID. |
| `VarTable` | List | Script variables. **StructID 0.** See **§3** of [Bioware Aurora Common GFF Structs](Bioware-Aurora-CommonGFFStructs). |

**`INVALID_OBJECT_ID`** = **`0x7F000000`**.

---

## See also

| Resource | Notes |
|----------|--------|
| [GFF-UTM](GFF-UTM) | KotOR merchant GFF |
| [GFF-File-Format](GFF-File-Format) | GFF overview |
| [Bioware-Aurora-Item](Bioware-Aurora-Item) | InventoryObject, `baseitems` / **StorePanel** |
| [GFF-GIT](GFF-GIT) | Store instances |
| [KEY-File-Format](KEY-File-Format) | Resource resolution |

---

*Edition notes: Per-page headers removed. PDF copy-paste errors corrected: **`LocName`** / **`Tag`** referred to “Item” → **store**; blueprint **`ID`** referred to “Item Blueprint” → **store** palette; **Table 2.4** title said “Item Instance” → **store** instance. **`see see`** in prose → single “see”. Anchor **#3-inventoryobject-struct** targets the Item spec’s §3.*
