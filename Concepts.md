# KotOR/TSL modding and engine concepts

This page defines core concepts used across the wiki. Format and tool pages link here to avoid duplicating long explanations.

## Resource resolution order

When the game needs a resource (by *ResRef* and **resource type**), it looks in a fixed sequence until the resource is found:

1. **Override folder** (`override/` in the game directory)
2. **Currently loaded MOD/ERF files** (e.g. the module being played)
3. **Currently loaded save game** (when in-game; situational — often exposed as a loaded SAV / save-side container)
4. **BIF files** indexed by **KEY** (vanilla game data)
5. **Hardcoded defaults** (if the engine provides them)

So anything in `override/` or in a loaded MOD takes precedence over vanilla BIF content. Mods that only add or replace files often place them in override; installers like TSLPatcher and HoloPatcher write there and/or into MOD files.

### How the resource manager resolves a request

The engine’s resource manager resolves a *demand* by first checking whether the resource is already loaded or cached. If not, it routes the request to a back end depending on where the resource lives: directory (override or filesystem), encapsulated container ([MOD/ERF](ERF-File-Format)), resource file, or BIF *image*. Each back end opens the correct file or container and returns the data. The [KEY](KEY-File-Format) is consulted only when the source is the BIF set (step 4 above). Override and MOD/ERF are always tried before any KEY/BIF lookup.

### Role of the KEY file

The KEY (e.g. `chitin.key`) maps *ResRef* + resource type to a location inside a [BIF](BIF-File-Format). It does not implement steps 1–3; higher-priority sources can shadow KEY-indexed assets without editing the KEY. For the binary layout of KEY files, see [KEY-File-Format](KEY-File-Format).

## ResRef (resource reference)

A **ResRef** is the resource’s name: a short string (up to 16 characters in KotOR, null-padded in binary). Together with a **resource type** (numeric ID; see [Resource type identifiers](#resource-type-identifiers) and [GFF-File-Format](GFF-File-Format#gff-data-types)), the engine uses the ResRef to look up the resource via the resolution order above. Examples: `"danm13"` (area), `"nwscript"` (NSS), `"appearance"` (2DA). Definition and data type: [GFF-File-Format](GFF-File-Format#gff-data-types). KEY and BIF store ResRefs to map names to locations in BIFs; ERF/MOD store ResRefs inside the container.

## Override folder

The **override folder** is the directory named `override` in your KotOR or TSL game root. Files placed there are loaded before any BIF (vanilla) content. Modders use it for global replacements or additions: textures, models, scripts, 2DAs, dialog TLK, and GFF-based resources (creatures, items, etc.). Only one file per ResRef+type can be used at a time; if two mods put different files with the same name in override, one overwrites the other. For mergeable content (2DA, TLK), use an installer (TSLPatcher, HoloPatcher) that merges instead of overwriting. See [Mod-Creation-Best-Practices](Mod-Creation-Best-Practices#file-priority-and-where-to-put-your-files) and [Resource resolution order](#resource-resolution-order) above.

## BIF and KEY

**BIF** (BioWare Index File) files are read-only containers that hold the bulk of vanilla game resources (models, textures, 2DAs, scripts, etc.). **KEY** (e.g. `chitin.key`) is the master index: it maps ResRef + resource type to which BIF file and which entry inside that BIF. The game does not use BIFs directly by name; it uses the KEY to find the right BIF and offset. Mods do not modify KEY or BIF; they add content via override or MOD so that the engine finds their files first. See [KEY-File-Format](KEY-File-Format), [BIF-File-Format](BIF-File-Format).

## MOD / ERF

**ERF** (Encapsulated Resource File) is a container format that stores both ResRefs and resource data in one file. **MOD** files (e.g. `module_name.mod`) are ERFs used for modules; **SAV** and **HAK** are other ERF variants. When a module is loaded, the engine can satisfy resource requests from that MOD before falling back to KEY/BIF. So module-specific content (area GFFs, module 2DAs, etc.) is often packed into a MOD; global content is often placed in override. See [ERF-File-Format](ERF-File-Format) and [Resource resolution order](#resource-resolution-order) above.

## GFF (Generic File Format)

**GFF** is BioWare’s binary format for structured game data: areas (ARE), creatures (UTC), items (UTI), dialogues (DLG), placeables (UTP), and many others. Files are hierarchical (structs, fields, lists). The same GFF layout is used across Aurora/Odyssey games; KotOR and TSL use specific GFF types and field meanings. Modders edit GFF with tools (KotOR Tool, Holocron Toolset, K-GFF) or via TSLPatcher/HoloPatcher GFFList. See [GFF-File-Format](GFF-File-Format), [Bioware-Aurora-GFF](Bioware-Aurora-GFF).

## 2DA (two-dimensional array)

**2DA** files are tabular data: rows and columns used for items, spells, appearances, and most game configuration. The engine and GFF resources reference 2DA rows by index or label. Mods often add or edit rows (e.g. new appearance row, new spell); when multiple mods change the same 2DA, merging (e.g. via TSLPatcher 2DAList) avoids overwriting. See [2DA-File-Format](2DA-File-Format), [TSLPatcher-2DAList-Syntax](TSLPatcher-2DAList-Syntax).

## Resource type identifiers

KotOR uses hexadecimal resource type IDs inherited from the Aurora line and extended for Odyssey. The table below lists types seen across BioWare engines; many rows are unused in KotOR (marked in the description column).

| Resource Name | type ID | Description                                    |
| ------------- | ------- | ---------------------------------------------- |
| RES           | 0x0000  | Used for .res within the saves                     |
| BMP           | 0x0001  | Bitmap image                         |
| MVE           | 0x0002  | Movie/video file       Not used in KotOR                   |
| [TGA](https://en.wikipedia.org/wiki/Truevision_TGA)           | 0x0003  | TarGA image format                          |
| [WAV](WAV-File-Format)           | 0x0004  | Wave audio file (see [WAV File Format](WAV-File-Format)) |
| [INI](https://en.wikipedia.org/wiki/INI_file)           | 0x0007  | Configuration file (e.g., `swkotor.ini`, `swkotor2.ini`)                          |
| BMU           | 0x0008  | Unknown  Not used in KotOR                                |
| MPG           | 0x0009  | MPEG video  Not used in KotOR                            |
| [TXT](https://en.wikipedia.org/wiki/Text_file)           | 0x000A  | Text file  Not used in KotOR                                  |
| PLH           | 0x07D0  | *PLaceable Header* type.  Not used in KotOR                      |
| TEX           | 0x07D1  | Texture. Not used in KotOR                      |
| [MDL](MDL-MDX-File-Format)           | 0x07D2  | 3D [model](MDL-MDX-File-Format) file (see [MDL/MDX File Format](MDL-MDX-File-Format))                                   |
| THG           | 0x07D3  | Unknown. Not used in KotOR                                |
| FNT           | 0x07D5  | Font file. Not used in KotOR                                  |
| Lua           | 0x07D7  | Lua script. Not used in KotOR                             |
| SLT           | 0x07D8  | Unknown. Not used in KotOR                               |
| [NSS](NSS-File-Format)           | 0x07D9  | *NWScript* source code (see [NSS File Format](NSS-File-Format))                            |
| [NCS](NCS-File-Format)           | 0x07DA  | *Compiled NWScript* bytecode (see [NCS File Format](NCS-File-Format))                     |
| [MOD](ERF-File-Format)           | 0x07DB  | [*Module* ERF archive/container](ERF-File-Format)                         |
| [ARE](GFF-File-Format#are-area)           | 0x07DC  | *Area* definition (see [GFF-ARE](GFF-ARE))                                 |
| SET           | 0x07DD  | Unknown.  Not used in KotOR                               |
| [IFO](GFF-File-Format#ifo-module-info)           | 0x07DE  | *Module* InFOrmation (see [GFF-IFO](GFF-IFO))                              |
| BIC           | 0x07DF  | BlueprInt Creature. KotOR supports these but nobody uses them, use [UTC](GFF-UTC) instead.                  |
| [WOK](BWM-File-Format)           | 0x07E0  | *Walkmesh* (see [BWM File Format](BWM-File-Format))                                |
| [2DA](2DA-File-Format)           | 0x07E1  | *Two-Dimensional Array* data (see [2DA File Format](2DA-File-Format))                      |
| [TLK](TLK-File-Format)           | 0x07E2  | *Talk Table* (Localized Strings, see [TLK File Format](TLK-File-Format))                 |
| [TXI](TXI-File-Format)           | 0x07E6  | [TeXture Information](TXI-File-Format)                            |
| [GIT](GFF-File-Format#git-game-instance-template)           | 0x07E7  | [Game Instance Template](GFF-File-Format#git-game-instance-template) (see [GFF-GIT](GFF-GIT))                          |
| BTI           | 0x07E8  | Blueprint Template Item. KotOR supports these but nobody uses them, use [UTI](GFF-UTI) instead.                 |
| [UTI](GFF-File-Format#uti-item)           | 0x07E9  | [item templates](GFF-File-Format#uti-item) (see [GFF-UTI](GFF-UTI))                                   |
| BTC           | 0x07EA  | Blueprint Template Creature. KotOR supports these but nobody uses them, use [UTC](GFF-UTC) instead.                |
| [UTC](GFF-File-Format#utc-creature)           | 0x07EB  | [Creature Template](GFF-File-Format#utc-creature) (see [GFF-UTC](GFF-UTC))                               |
| [DLG](GFF-File-Format#dlg-dialogue)           | 0x07ED  | Dialogue/conversation (see [GFF-DLG](GFF-DLG))                           |
| ITP           | 0x07EE  | ITP format (legacy name for [GFF](GFF-File-Format)).                         |
| BTT           | 0x07EF  | Blueprint Template Trigger. KotOR supports these but nobody uses them, use [UTT](GFF-UTT) instead.                 |
| [UTT](GFF-File-Format#utt-trigger)           | 0x07F0  | *Trigger Template* (see [GFF-UTT](GFF-UTT)).                                |
| DDS           | 0x07F1  | *DirectDraw Surface Texture* (see [DDS File Format](DDS-File-Format)).                                |
| [UTS](GFF-File-Format#uts-sound)           | 0x07F3  | *Sound Template* (see [GFF-UTS](GFF-UTS)).                                |
| LTR           | 0x07F4  | *Letter Format* (see [LTR File Format](LTR-File-Format)). Not used in KotOR                                |
| [GFF](GFF-File-Format)           | 0x07F5  | Generic file format (container, see [GFF File Format](GFF-File-Format))                 |
| [FAC](GFF-File-Format#fac-faction)           | 0x07F6  | Faction                               |
| BTE           | 0x07F7  | Blueprint encounter                   |
| [UTE](GFF-File-Format#ute-encounter)           | 0x07F8  | [encounter template](GFF-File-Format#ute-encounter) (see [GFF-UTE](GFF-UTE))                              |
| BTD           | 0x07F9  | Blueprint door    Not used in KotOR     |
| [UTD](GFF-File-Format#utd-door)           | 0x07FA  | [door templates](GFF-File-Format#utd-door) (see [GFF-UTD](GFF-UTD))                                   |
| BTP           | 0x07FB  | Blueprint placeable   Not used in KotOR  |
| [UTP](GFF-File-Format#utp-placeable)           | 0x07FC  | [placeable templates](GFF-File-Format#utp-placeable) (see [GFF-UTP](GFF-UTP))                              |
| DTF           | 0x07FD  | Unknown  Not used in KotOR                                |
| GIC           | 0x07FE  | Unknown  Not used in KotOR                                |
| [GUI](GFF-File-Format#gui-graphical-user-interface)           | 0x07FF  | User interface definition (see [GFF-GUI](GFF-GUI))                       |
| CSS           | 0x0800  | Unknown  Not used in KotOR                                |
| CCS           | 0x0801  | Unknown  Not used in KotOR                                |
| BTM           | 0x0802  | Blueprint merchant    Not used in KotOR                |
| [UTM](GFF-File-Format#utm-merchant)           | 0x0803  | Merchant/store template (see [GFF-UTM](GFF-UTM))                         |
| [DWK](BWM-File-Format)           | 0x0804  | Door walkmesh (see [BWM File Format](BWM-File-Format))                                |
| [PWK](BWM-File-Format)           | 0x0805  | Placeable walkmesh (see [BWM File Format](BWM-File-Format))                                |
| BTG           | 0x0806  | Blueprint trigger  Not used in KotOR       |
| UTG           | 0x0807  | Unknown            Not used in KotOR   |
| [JRL](GFF-File-Format#jrl-journal)           | 0x0808  | Journal/quest log (see [GFF-JRL](GFF-JRL))                               |
| SAV           | 0x0809  | [Save game containers](ERF-File-Format) (see [ERF File Format](ERF-File-Format))                               |
| [UTW](GFF-File-Format#utw-waypoint)           | 0x080A  | [Waypoint Template](GFF-File-Format#utw-waypoint)                               |
| 4PC           | 0x080B  | Unknown  Not used in KotOR          |
| [SSF](SSF-File-Format)           | 0x080C  | [Sound Set Files](SSF-File-Format) (see [SSF File Format](SSF-File-Format))                                  |
| HAK           | 0x080D  | Hak pak container. Not used in KotOR                                |
| NWM           | 0x080E  | Neverwinter Nights module ([ERF](ERF-File-Format) variant, not used in KotOR)                                 |
| BIK           | 0x080F  | Bink video format                                |
| PTM           | 0x0811  | Unknown       Not used in KotOR         |
| PTT           | 0x0812  | Unknown       Not used in KotOR         |
| [ERF](ERF-File-Format)           | 0x270D  | Encapsulated Resource File (see [ERF File Format](ERF-File-Format))                      |
| [BIF](BIF-File-Format)           | 0x270E  | Bioware Index File (container, see [BIF File Format](BIF-File-Format))                    |
| [KEY](KEY-File-Format)           | 0x270F  | [KEY](KEY-File-Format) table ([BIF](BIF-File-Format) index, see [KEY File Format](KEY-File-Format))                          |

## Language IDs (KotOR)

Language IDs are typically represented as an enum. They are shared across Aurora/Odyssey-era engines; newer titles may add values but usually stay backward compatible.

**KotOR (Odyssey)** ships `dialog.tlk` per language where localized builds exist; the common IDs used in documentation and tools are:

| Language        | ID | Notes                                |
| --------------- | -- | ------------------------------------ |
| English         | 0  |                                      |
| French          | 1  |                                      |
| German          | 2  |                                      |
| Italian         | 3  |                                      |
| Spanish         | 4  |                                      |
| Polish          | 5  | cp-1250; KotOR 1 release only        |

**Reference**: **[xoreos-docs](https://github.com/xoreos/xoreos-docs)** ([Mirror: th3w1zard1/xoreos-docs](https://github.com/th3w1zard1/xoreos-docs)): [`specs/torlack/basics.html`](https://github.com/xoreos/xoreos-docs/blob/master/specs/torlack/basics.html) — Torlack’s Aurora basics (NWN-focused; language IDs apply to KotOR).

### See also

- [KEY-File-Format](KEY-File-Format) -- KEY/BIF index (binary layout)
- [GFF-File-Format](GFF-File-Format) -- ResRef and GFF types
- [Mod-Creation-Best-Practices](Mod-Creation-Best-Practices) -- Where to put files, merging
- [Home](Home) -- Wiki hub (formats, tools, tutorials)
- [TLK-File-Format](TLK-File-Format) -- `dialog.tlk` and StrRefs
