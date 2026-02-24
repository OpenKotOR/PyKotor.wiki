# Ghidra Reverse Engineering Guide for KotOR Analysis

**A practitioner's deep dive into static binary analysis with Ghidra, focused on analyzing Star Wars: Knights of the Old Republic (KotOR) game binaries**

*By [th3w1zard1/OldRepublicDevs] and [LaneDibello/OpenKotOR] | Updated February 2026*

---

## Table of Contents

1. [Introduction](#introduction)
2. [Ghidra Architecture Overview](#ghidra-architecture-overview)
3. [Project Setup and Repository Management](#project-setup-and-repository-management)
4. [The Code Browser: Your Primary Workspace](#the-code-browser-your-primary-workspace)
5. [Symbol Tree: The Entry Point for Analysis](#symbol-tree-the-entry-point-for-analysis)
6. [Data Type Manager: Structuring Memory](#data-type-manager-structuring-memory)
7. [The Listing View: Ground Truth](#the-listing-view-ground-truth)
8. [Decompiler View: High-Level Reconstruction](#decompiler-view-high-level-reconstruction)
9. [Function Analysis Deep Dive](#function-analysis-deep-dive)
10. [Calling Conventions: x86 Focus](#calling-conventions-x86-focus)
11. [Custom Storage and Non-Standard Patterns](#custom-storage-and-non-standard-patterns)
12. [Structures and Memory Layout](#structures-and-memory-layout)
13. [Virtual Tables (vtables) and C++ Dispatch](#virtual-tables-vtables-and-c-dispatch)
14. [Template Classes and Container Types](#template-classes-and-container-types)
15. [Common Decompiler Artifacts and Anti-Patterns](#common-decompiler-artifacts-and-anti-patterns)
16. [Practical Analysis Workflow](#practical-analysis-workflow)
17. [Scripting and Automation](#scripting-and-automation)
18. [Additional Tools and Resources](#additional-tools-and-resources)
19. [References and Further Reading](#references-and-further-reading)

---

## Introduction

### Purpose and Scope

This guide provides a comprehensive, production-ready framework for performing reverse engineering on the Star Wars: Knights of the Old Republic (KotOR) game binaries using Ghidra, the NSA's open-source software reverse engineering (SRE) framework. While the examples and workflows are KotOR-specific, the principles, techniques, and mental models apply broadly to any x86 Windows executable compiled with Microsoft Visual C++ 2003-era optimizations.

### What Makes This Guide Different

Unlike introductory Ghidra tutorials, this guide:

- **Assumes production constraints**: You're analyzing a 1.5MB+ stripped binary with aggressive compiler optimizations
- **Focuses on patterns, not just tools**: You'll learn to recognize compiler idioms, vtable dispatch patterns, and template instantiation artifacts
- **Bridges assembly and decompiled C++**: Every high-level construct is traced back to its x86 representation
- **Addresses real limitations**: Ghidra's vtable support, template handling, and optimizer artifacts are discussed candidly with workarounds
- **Provides decision frameworks**: When to trust decompiled output, when to write custom storage definitions, when to accept "good enough" analysis

### Prerequisites

- **Assembly fundamentals**: x86 instruction set, registers (EAX, ECX, ESP, EBP), stack frames, calling conventions
- **C++ knowledge**: Classes, inheritance, virtual functions, templates, STL containers
- **Reverse engineering basics**: Familiarity with concepts like cross-references (xrefs), control flow graphs, data flow analysis
- **Ghidra installation**: Version 10.x or later (examples use 11.x/12.x features)

### Target Audience

This guide is designed for:

- **Game modders** seeking to understand engine internals for patches, mods, or restoration projects
- **Security researchers** analyzing closed-source Windows binaries with similar characteristics
- **Reverse engineering students** wanting a real-world case study beyond CTF challenges
- **Tool developers** building automation/plugins for Ghidra workflows

---

## Ghidra Architecture Overview

### High-Level Architecture

```mermaid
flowchart TD
    A[Binary File] --> B[Ghidra Loader]
    B --> C[Program Database]
    C --> D[Analysis Engine]
    D --> E[Decompiler]
    D --> F[Data Flow]
    D --> G[Symbol Analysis]
    E --> H[Decompiled Code]
    F --> H
    G --> H
    C --> I[Code Browser UI]
    I --> J[Listing View]
    I --> K[Decompiler View]
    I --> L[Symbol Tree]
    I --> M[Data Type Manager]
```

Ghidra operates as a database-backed analysis framework. When you import a binary:

1. **Loading Phase**: The loader ([source](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Base/src/main/java/ghidra/app/util/bin/format)) parses the executable format (PE, ELF, Mach-O) and populates the initial program database
2. **Analysis Phase**: Auto-analysis runs multiple passes ([analysis documentation](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Base/src/main/java/ghidra/app/plugin/core/analysis)) to:
   - Identify functions (function boundary detection)
   - Recover stack frames and parameter signatures
   - Infer data types from usage patterns
   - Build cross-reference graphs (code ↔ code, code ↔ data)
3. **Decompilation Phase**: The decompiler ([decompiler source](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Decompiler/src/decompile/cpp)) translates machine code into pseudo-C representation using:
   - P-code intermediate representation
   - SSA (Static Single Assignment) transformations
   - Type propagation heuristics
   - High-level control flow reconstruction

### Key Concepts

**Program Database**: All analysis results (functions, symbols, types, comments, bookmarks) are stored in a versioned, transactional database. This enables:
- Incremental analysis (add new findings without reanalyzing everything)
- Collaborative workflows (server-based shared repositories)
- Undo/redo for all operations

**P-code**: Ghidra's register-transfer language ([P-code specification](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/Decompiler/src/main/doc/decompileplugin.xml)). Every instruction set (x86, ARM, MIPS) is translated to P-code before decompilation. This architecture-agnostic IR enables:
- Unified decompilation logic across platforms
- Emulation support (Ghidra's emulator runs P-code)
- Custom instruction set support via SLEIGH processor specifications

**SLEIGH**: Domain-specific language for describing instruction semantics ([SLEIGH documentation](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Decompiler/src/main/doc)). KotOR's x86 instructions are defined in `x86.slaspec`, covering:
- Instruction encoding/decoding
- P-code translation rules
- Register semantics
- Calling convention defaults

---

## Project Setup and Repository Management

### What Is a Ghidra Project?

A Ghidra **project** is made up of different **repos** (repositories). Each repo represents a single executable binary. Whenever you double-click one of those repos, it opens the **Code Browser** for that binary — your primary analysis workspace.

That's the core of it. No special setup ritual required. Import a binary, Ghidra writes it into a project repo, and from there everything else — symbol recovery, data typing, decompilation — is associated with that specific repo on disk.

### Real-World Organization: The KotOR Ghidra Server

In the original internal analysis workflow, repos were organized by **version and platform**. For KotOR, that looked like this:

```
Ghidra Server
├── Android (v1.0)
├── iOS (v2.1)
├── MacOS (Steam)
├── Amazon Games
├── GOG Windows  ← primary focus
├── Xbox (Original)
└── Xbox 360 (BC)
```

### Public Ghidra Server Access (OpenKotOR)

For community access, we host a public read-only Ghidra server with a single primary repository for this documentation set.

**Connection details:**

- **IP / host**: `170.9.241.140`
    > *note: if that ip doesn't work, try `biodecompwarehouse.openkotor.com`*
- **Port**: `13100`
- **Username (read-only)**: `OpenKotOR`
- **Password (read-only)**: `MuchaShakaPaka`

**Repository naming guidance:**

- Current public repository for this guide: `Odyssey`
- If additional repositories are added later, this document continues to cover `Odyssey` unless explicitly noted otherwise.

The account above is intentionally read-only, so users can browse, analyze, and learn without modifying shared project state.

<img width="640" height="360" alt="frame_0003" src="https://github.com/user-attachments/assets/80998802-90d5-45bf-ac5e-1f6dbd5d8aab" />

*Figure 1: The Ghidra project browser showing repositories organized by version and platform. The Windows GOG build is the reference implementation used throughout this guide.*

The GOG Windows version of KotOR 1 is the most heavily reverse-engineered binary currently available, featuring extensive labeling and analysis. It serves as the primary reference for platform comparisons and everything demonstrated in this guide.

> **Why GOG Windows, not Steam or disc?** The GOG 1.03b build is the most stable and most-studied. It's been the foundation for hundreds of community reverse engineering hours, meaning the symbol database is far more complete than any other platform build. That accumulated labeling work — ~155,000 symbols identified — is what enables the kind of clean decompilation output you'll see throughout this guide.

### What "Heavily Analyzed" Actually Means

The GOG repo is "very heavily labeled," and we are talking about the difference between:

**Raw / fresh repo** (just imported):
- Most functions are `FUN_00401234` (Ghidra auto-generates address-based names)
- Structures are unnamed offsets like `field_0x4`, `field_0xC`
- No comments, minimal context

**Heavily analyzed repo** (hundreds of hours of manual work accumulated):
- Named functions: `CSWSCreature::ApplyDamage`, `CExoArrayList<CSWSObject*>::Add`, etc.
- Fully typed structures with all fields named, typed, and commented
- Enums applied throughout (magic numbers replaced with `EFFECT_HEAL`, `MAINHAND`, etc.)
- ~155,000 symbols labeled, ~2,000 structures defined
- Cross-platform annotations enabling Xbox/iOS comparison

This guide uses examples drawn from that heavily analyzed GOG repo, so the decompilation snippets and symbol names you see are the result of accumulated community work, not what you'd see fresh out of auto-analysis.

---

> **Further Reading — PE Format and Import Details**: If you're importing a binary for the first time and need to understand Ghidra's import dialog, auto-analysis settings, and the PE format internals of `swkotor.exe`, see the [Technical Reference](#technical-reference-import-and-analysis-setup) appendix at the end of this guide.

---

## The Code Browser: Your Primary Workspace

Opening any repository from the project browser launches the **Code Browser** — the main analysis interface for Ghidra. The GOG Windows KotOR build serves as the reference implementation throughout this guide, with examples drawn from its extensively analyzed state.

<img width="640" height="360" alt="frame_0005" src="https://github.com/user-attachments/assets/dfb32a31-64da-406d-aa63-9d9de4afc82f" />

*Figure 2: The Ghidra Code Browser open on the KotOR GOG Windows repository. Left panel: Symbol Tree (top) and Data Type Manager (bottom). Center: Listing view (the assembly ground truth). Right: Decompiler view. Bottom: function call trees, console, bookmarks.*

### The Four Primary Panels

```mermaid
flowchart LR
    A[Symbol Tree\nleft-top] -->|"entry point for search"| B[Listing View\ncenter]
    B -->|"ground truth"| C[Decompiler View\nright]
    D[Data Type Manager\nleft-bottom] -->|"types propagate into"| C
```

**Symbol Tree** (left-top)
Your primary entry point for finding things. Search all classes, namespaces, functions, labels, imports, and exports across the entire binary. When you know what you're looking for — a class name, a function, a global variable — this is where you start.

**Data Type Manager** (left-bottom)
All the type definitions for the repo: structures, unions, enums, typedefs, and function signatures. Shows multiple archives (the game's own types, Windows headers, Ghidra built-ins). This is where you define and refine the shape of memory.

**Listing View** (center)
The assembly-level view. This is ground truth — the actual machine code. Everything else in Ghidra is inference built on top of what's here. Trust the Listing above the decompiler.

**Decompiler View** (right)
Ghidra's best attempt at reconstructing readable C from the assembly. Navigate-aware: clicking a function in the listing updates the decompiler, and vice versa. Useful for intuition, not gospel. "It's a heuristic, not an algorithm."

### Workflow: How These Panels Connect

The standard workflow flows from left to right:

1. **Symbol Tree** → Search for a class or function name
2. **Listing** → Navigate to it, verify the actual machine instructions
3. **Data Type Manager** → Define or refine types: structures, enums, calling conventions
4. **Decompiler** → Read the reconstructed code after typing is applied

Changes in the Data Type Manager propagate immediately into both the Listing annotations and the Decompiler output. Rename a field in a structure, and every reference to that field across the decompiler updates live.

### Window Management Tips

- **Coupled cursor**: Keep the Listing and Decompiler linked so clicking any instruction auto-updates the decompiled view
- **'G' hotkey**: Go to any address or label instantly — this is the primary navigation tool for address-aware analysis
- **Bottom dock** holds: Function Call Trees, Bookmarks, Console, Symbol Table — each covered in the Other Tools section below

---

## Symbol Tree: The Entry Point for Analysis

### Overview

The Symbol Tree ([implementation](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Base/src/main/java/ghidra/app/plugin/core/symboltree)) lets you **search through all of the symbols in the entire game** — every class, namespace, function, label, import, and export in the binary. It serves as your primary entry point whenever you need to locate something within the executable.

The categories the Symbol Tree exposes:

```
Symbol Tree
├── Imports        ← DLLs the game loads: KERNEL32, USER32, MSVCR71, etc.
│   ├── KERNEL32.DLL
│   │   ├── CreateFileA
│   │   ├── ReadFile
│   │   └── ...
│   └── MSVCR71.DLL
│       ├── malloc
│       ├── free
│       └── ...
├── Exports        ← For a Windows .exe, this is just the entry point (WinMain)
│   └── WinMain
├── Functions      ← All functions identified in the binary
│   ├── Global Functions
│   └── Namespaced Functions (classes)
├── Classes        ← C++ classes recovered from RTTI or manual analysis
│   ├── CSWSCreature
│   │   ├── Constructor
│   │   ├── Destructor
│   │   ├── AddHitPoints
│   │   ├── GetHitPoints
│   │   └── ... (200+ methods for server-side creatures)
│   ├── CSWSObject
│   ├── CExoArrayList<T>
│   └── ...
├── Labels         ← Named data addresses (global variables, jump targets)
│   ├── g_AppManager
│   └── ...
└── Namespaces
    ├── std
    └── ...
```

### Search Strategies

#### 1. Class-Based Discovery

**Scenario**: You want to understand creature stat management.

**Approach**:
```
Symbol Tree Search: "CSWSCreature"
Results:
- CSWSCreature (class namespace)
  ├── SetSTR (set strength)
  ├── GetSTR (get strength)
  ├── SetDEX (set dexterity)
  ├── GetDEX
  └── ... (all methods prefixed with class name or in class namespace)
```

When searching for components related to server-side creatures, querying `CSWSCreature` will return the class namespace. Expanding this namespace reveals all the functions implemented by the class, which for server creatures encompasses a vast array of methods.

<img width="640" height="360" alt="frame_0007" src="https://github.com/user-attachments/assets/cae4b95e-f5be-47ff-8526-de8fc85f46d2" />

*Figure 3: Searching for "CSWSCreature" in the Symbol Tree reveals all methods implemented by the server-side creature class.*

In heavily analyzed builds, class methods are organized under their class namespace. In stripped builds, you may need to use naming patterns:

```
# Mangled names in stripped builds
?SetSTR@CSWSCreature@@QAEXH@Z  // void CSWSCreature::SetSTR(int)
```

Ghidra's MSVC demangler ([source](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/MicrosoftDemangler/src/main/java/ghidra/app/plugin/core/demangler/)) parses these automatically if present.

#### 2. Keyword → Global Variables and Functions

Another powerful search pattern involves querying for subsystem keywords and scrolling past class method results to find global variable definitions:

```
Symbol Tree search: "enable"

Results (past class methods):
- g_EnableShadows     ← global flag in .data
- g_EnableBeams       ← global flag in .data
- EnableAI            ← function
- DisableAI           ← function
```

Searching for subsystem keywords and then scrolling past the class section reveals global flags and configuration variables. In KotOR, these subsystem toggles are typically plain globals in the `.data` section, each accessed by many functions and serving as a central hub of cross-references.

<img width="640" height="360" alt="frame_0009" src="https://github.com/user-attachments/assets/066b5896-9e35-4014-9be3-419f85fa8625" />

*Figure 4: Searching "enable" in the Symbol Tree turns up global rendering enable flags. The same search across the class section would also surface any method or label with "enable" in the name.*

#### 3. Advanced Filters: Regex

The Symbol Tree has filter options beyond plain text match. While basic searches are typically sufficient, advanced filter settings, such as regular expressions, are available.

Activating the regex filter (the `.*` toggle in the filter bar) lets you write patterns:

```
^Get[A-Z].*    →  all getter methods across every class
.*Damage.*     →  every symbol with "Damage" anywhere in the name
^CSWS.*        →  every server-side class
```

### What's Covered by a "Heavily Analyzed" Symbol Tree

In the extensively analyzed GOG Windows KotOR repository used as the reference, you'll find approximately **~155,000 symbols labeled**. When you pull up `CSWSCreature`, you see the result of that work: every method named, every class organized into a corresponding namespace, every global variable labeled. In a raw import, you'd see `FUN_00401234` everywhere.

The Symbol Tree is only as useful as the accumulated analysis behind it — which is exactly why having access to the shared Ghidra server repo (or working from a community-built export) makes such a large practical difference.

---

## Data Type Manager: Structuring Memory

The Data Type Manager ([source](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Framework/SoftwareModeling/src/main/java/ghidra/program/model/data)) shows **all of the types defined in this repo** — every structure, union, enum, typedef, and function signature you've built up during analysis. It is the other half of the left panel, companion to the Symbol Tree.

The type categories:
- **Structures** — classes mapped to sequential memory layouts
- **Unions** — overlapping interpretations of the same memory region
- **Enums** — named numeric constants (game effects, genders, item categories, etc.)
- **Typedefs** (function signatures) — return type, calling convention, parameter list
- **Pointers** — technically present but hidden by default, since they're redundant with their target type

### The Three Archives

<img width="640" height="360" alt="frame_0010" src="https://github.com/user-attachments/assets/5b1ff033-d81f-4df6-9a21-9392e2b983ea" />

*Figure 5: The Data Type Manager showing the three type archives. The red `swkotor.exe` archive is the primary one — all game-specific types live here.*

The red archive, `swkotor.exe`, is the primary repository for the program's types. The Windows archive contains the included Windows headers, while the built-in types archive holds standard types inherent to Ghidra.

| Archive | Contents |
|---------|---------|
| **swkotor.exe** (red, primary) | All game-specific types: `CSWSCreature`, `CExoArrayList`, `CResGFF`, enums, etc. |
| **Windows types** | Windows API types (`HWND`, `DWORD`, `LPSTR`, etc.) — auto-loaded from PE imports |
| **Built-in types** | Ghidra primitives always present (`int`, `short`, `byte`, etc.) |

Within `swkotor.exe`, the types are organized into subdirectories:

```
swkotor.exe
├── CodeTypes/          ← Main structural types (CSWSObject, etc.)
├── Enums/              ← All enums grouped together (GameEffects, Gender, etc.)
├── FunctionSignatures/ ← Calling convention + parameter definitions
└── ...
```

Maintaining consistent organization — grouping related types, enums, and function signatures — significantly improves discoverability and maintenance.

### Example 1: Opening the `CSWSObject` Structure

To examine `CSWSObject` — the base class for all server-side game objects — open it directly from the Data Type Manager:

```
Data Type Manager → swkotor.exe → CodeTypes → CSWSObject (double-click)
```

This opens the **Structure Editor**, which shows:
- The structure's name, description, and total byte size
- A table: each row is a field with its offset, type, name, and comment

Example layout for `CSWSObject`:

```
Offset │ Type              │ Name
───────┼───────────────────┼────────────────
0x00   │ CSWSObject_vtbl*  │ __vftable
0x04   │ uint32            │ m_nObjectID
0x08   │ CExoLocString     │ m_sName
0x??   │ CExoLocString     │ m_sDescription
0x??   │ ...               │ ...
```

<img width="640" height="360" alt="frame_0011" src="https://github.com/user-attachments/assets/bee15a5f-b9b1-4ec4-97ba-fd47644fbf55" />

*Figure 5b: The Structure Editor for CSWSObject, showing its fields, types, and offsets.*

When a structure is defined, any code that accesses it through a typed pointer immediately reflects the field names in the Decompiler view. Instead of `*(int*)(obj + 0x4)`, you see `obj->m_nObjectID`.

### Example 2: `GameEffects` Enum

Enums are kept in their own directory within the archive — `swkotor.exe → Enums`. The `GameEffects` enum defines all spell and effect constants:

```c
enum GameEffects {
    EFFECT_ENTANGLE         = 0,
    EFFECT_POISON           = 1,
    EFFECT_ABILITY_INCREASE = 2,
    EFFECT_ABILITY_DECREASE = 3,
    EFFECT_DAMAGE           = 4,
    EFFECT_HEAL             = 5,
    // ... 100+ values
};
```

Organizing enums into a dedicated directory facilitates reference to various game effects (entangle, poison, ability modifications, etc.), which are represented numerically in the compiled code.

<img width="640" height="360" alt="frame_0013" src="https://github.com/user-attachments/assets/b9a6ab93-e14c-4199-975b-b28b2cdddc61" />

*Figure 5c: The GameEffects enum in the Data Type Manager, mapping numeric values to readable names.*

The value of this is immediately visible in decompiled code: before applying the enum, you see `effectType == 5`. After applying it to the relevant function parameter, you see `effectType == EFFECT_HEAL`. All the magic numbers become readable.

### Example 3: The `CRes` Union — When the Optimizer Sees Two Things at Once

This is one of the more interesting uses of unions in KotOR. The resource name stored in a `CRes` object is 16 bytes long. Depending on the operation, the MSVC optimizer will treat those 16 bytes as:

- `char[16]` — for string comparisons and operations
- `uint32[4]` — for fast 4-at-a-time integer comparisons

Without a union, the decompiler is forced to emit ugly casts every time it sees the integer access pattern:

```cpp
// Without union — forced cast, messy
if (*(uint32*)(&res->name[0]) == 0x0) { ... }
```

With `CResInternal` defined as a union:

```c
union CResInternal {
    char  asString[16];    // 16-byte name as characters
    uint32 asInts[4];      // 16-byte name as 4 uint32s
};
```

The decompiler can now express both access patterns cleanly:

```cpp
// With union — readable
if (res->internal.asInts[0] == 0x0) { ... }
```

Unions are particularly useful when the optimizer treats a resource as four integers in some contexts and as sixteen characters in others. Implementing a union significantly improves the clarity and readability of the decompiled code.

This is a recurring pattern in KotOR analysis: the compiler performs type-punning that is perfectly valid at the machine level but confusing without the right type definition. Unions are the solution.

### "Find Uses Of" — Tracing a Type Through the Codebase

One of the most powerful Data Type Manager features is **Find Uses Of**: right-click any type and Ghidra searches the entire repository for every function, structure field, or cast that references it.

**Example**:

```
Data Type Manager → [inventory slot enum] → Right-click → Find Uses Of
```

The results list every callsite. Clicking one navigates directly to that location and highlights how the enum value appears in decompiled output. When `GetItemInSlot` is called with value `16`, applying the enum marks it as `MAINHAND`, eliminating memorization of numeric constants.

This iterative refinement cycle — define a type, run Find Uses Of, validate each usage, confirm correctness — progressively improves decompiler readability.

<img width="640" height="360" alt="frame_0012" src="https://github.com/user-attachments/assets/c6fc3284-00d9-4013-a00c-b20ea10baf40" />

*Figure 6: After running "Find Uses Of" on an inventory slot enum, Ghidra shows every function that passes or receives that type. The highlighted callsite shows the magic number `16` now labeled as `MAINHAND`.*

### Inheritance via Composition

Ghidra lacks native C++ inheritance support in its data type system. The standard workaround: model the parent class as the **first field** of the derived class structure.

```c
struct CSWSObject {
    CSWSObject_vtbl* __vftable;  // 0x00
    uint32 m_nObjectID;          // 0x04
    // ...
};

struct CSWSCreature {
    CSWSObject parent;   // ← first field = entire parent struct (offset 0x00)
    uint32 m_nRace;      // ← immediately follows parent
    uint32 m_nClass;
    // ...
};
```

This way, `creature->parent.m_nObjectID` works correctly, and the offset arithmetic is preserved. The vtable pointer lives at offset 0 of the parent, which the creature also inherits at its own offset 0 — matching the actual memory layout.

> **Note on Alignment**: MSVC 2003 aligns `int`/pointer to 4-byte boundaries, `short` to 2-byte, etc. If computed structure size doesn't match empirically observed size, check for hidden padding fields or vtable pointers.

---

## The Listing View: Ground Truth

The Listing view is the **raw disassembly** — the machine code as Ghidra reads it off disk, with labels, comments, and cross-reference annotations layered on top. It is the source of truth. The decompiler is a guess; the listing is what actually runs.

<img width="640" height="360" alt="frame_0042" src="https://github.com/user-attachments/assets/8eb4a433-f596-4032-9d23-477e56e99bd1" />

*Figure 7: The Listing view showing annotated disassembly with labels, cross-reference counts, and inline comments alongside raw bytes and instructions.*

### Navigating Around

The navigation toolbar (top of Listing) has buttons for jumping to the next function, label, or undefined region. The keyboard equivalents:

| Key | Action |
|-----|--------|
| `F` | Go to next function |
| `N` | Go to next defined label |
| `U` | Go to next undefined code region |
| `G` | Go to address (type any address or label) |

**Double-clicking a label** in the Listing navigates directly to the definition of that label. If you're reading code and you see a reference to `g_AppManager`, double-click the label itself and Ghidra jumps to wherever that global lives.

Navigation shortcuts in the Listing accelerate analysis significantly.

### Cross-References (XREFs)

Every address that is referenced from somewhere else has an XREF count shown inline above it in the Listing:

```asm
g_AppManager                    XREF[50]:  00401234, 004015A0, ...
00a34568  undefined4   ??
```

The `XREF[50]` means 50 different locations in the code reference this address. Clicking the XREF annotation expands it into a full list. From there, clicking any individual XREF takes you directly to that callsite.

For example, the application manager global (`g_AppManager`) has approximately 50 cross-references, indicating that 50 different functions or code paths read or write that pointer. Navigating to one of these references reveals its usage in the code.

<img width="640" height="360" alt="frame_0025" src="https://github.com/user-attachments/assets/afed3ac7-59a5-4c8d-b303-2bedcf05fd3f" />

*Figure 7b: The Listing view showing the cross-references (XREFs) for the `g_AppManager` global variable.*

### Data Typing in the Listing

A common operation when defining new structures or finding unrecognized data is to clear and retype bytes directly in the Listing. The workflow:

1. Navigate to the target bytes (e.g., a region of undefined bytes)
2. Select the range
3. Right-click → **Data** → choose a type (or use keyboard shortcuts: `B` for byte, `W` for word, `D` for dword)
4. For strings: right-click → **Data** → **String** — Ghidra parses until the null terminator

Once typed, the bytes display in a human-readable form and the decompiler will recognize them on the next decompile pass.

Once typed as a string, Ghidra marks it up wherever it is used throughout the code.

<img width="640" height="360" alt="frame_0035" src="https://github.com/user-attachments/assets/2aa5e4b0-cdec-48ee-b8ee-1e8f6c9e165f" />

*Figure 7c: Typing raw bytes as a string in the Listing view. This makes the string readable and updates all references to it in the decompiler.*

The effect propagates: everywhere that accesses that address now shows the named label for the string or data type rather than a raw hex constant.

### The Instruction Info Window

There's a small window (accessible via Windows → Instruction Info) that shows the **detailed breakdown of whatever instruction is selected** in the Listing. This includes:

- The exact operands and their types (register, memory dereference, immediate)
- The P-code translation (Ghidra's internal representation)
- The addressing mode decoded in plain English

The Instruction Info window provides details such as the input and output objects for the selected instruction.

This is most useful when diagnosing why the decompiler produced unexpected output — checking the P-code at a specific instruction often reveals what the decompiler "sees" vs. what you expect.

<img width="640" height="360" alt="frame_0048" src="https://github.com/user-attachments/assets/db25fb44-4cc1-4035-bf68-eda0f8c447c2" />

*Figure 8: The Instruction Info window (bottom-right) showing operand detail for a selected instruction in the Listing.*



---

## Decompiler View: High-Level Reconstruction

The Decompiler view ([source](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Decompiler)) sits on the right half of the Code Browser. It shows the selected function as reconstructed pseudo-C: the computer's best attempt to reverse the compilation process.

<img width="640" height="360" alt="frame_0060" src="https://github.com/user-attachments/assets/d12195ba-cc2f-4d4c-a3d5-d6bc8a326ba0" />

*Figure 9: The Decompiler view showing a typed, annotated function. Parameter names, types, and local variable names have been applied to improve readability.*

### How It Tracks the Current Function

The decompiler always shows **the last function whose code was selected in the Listing**. Moving the cursor around in the Listing updates it — but only when you move into a code region. If you navigate into the `.data` section (a global variable address, for example), the decompiler does **not** reset to blank. It keeps showing whatever function was last active.

The decompiler only updates when a code section is selected; jumping to the data section will not refresh its view.

### Core Hotkeys

| Hotkey | Action |
|--------|--------|
| `L` | Rename the variable or label under the cursor |
| `;` | Edit the function signature (return type, calling convention, parameters) |
| Double-click | Navigate to the definition of a function, variable, or type |

**Renaming** is the most important operation. As you identify what `param_1` is, press `L` on it and give it a real name. This name persists across the entire program: every call to that function will show the named parameter.

**Editing the function signature** (`;` or right-click → Edit Function Signature) is how you set the return type, calling convention, and parameters. The dialog shows the parameters as a table with their types, names, and storage locations.

Function edits center on two primary actions: renaming symbols (`L`) and refining definitions (`;` for signature).

<img width="640" height="360" alt="frame_0095" src="https://github.com/user-attachments/assets/16df4adf-bfc6-453f-9cc9-c01bacdd78c0" />

*Figure 9b: The Edit Function Signature dialog, where you define the return type, calling convention, and parameters for a function.*

**Important**: the function's **namespace** (i.e., which class it belongs to) is set by using *Rename Function* — not via Edit Function Signature. To label a function as `CSWSCreature::Update`, you rename it with `CSWSCreature` as the namespace field, not via the signature dialog.

### The Refresh Button

There is a refresh button in the Decompiler toolbar, but Ghidra's decompiler typically updates automatically on type or signature changes. The button is rarely needed in standard workflows.

### Unreachable Code

A useful option under **Edit → Tool Options → Decompiler → Analysis**:

**Display Unreachable Code** — toggling this on makes the decompiler show code that it has determined can never be reached (e.g., code after a `return` statement that has no fallthrough path).

This option can expose unreachable blocks, which is useful when auditing compiler edge cases and dead-path behavior.

### The Fundamental Constraint

The decompiler does not produce ground truth. It translates machine behavior into *plausible* C-like code. What it cannot do is recover lost information: variable names, comments, original types, original control flow intent — all of that is gone once the code is compiled.

Decompiler output is heuristic by design, so quality varies by function complexity, optimization level, and available type information.

The Listing view shows what the machine does. The Decompiler view shows Ghidra's interpretation of what a C programmer wrote to produce those instructions. The interpretation is often good. It is not always correct.

---

## Function Analysis Deep Dive

### Function Attributes

```mermaid
flowchart LR
    A[Function] --> B[Name/Namespace]
    A --> C[Signature]
    A --> D[Calling Convention]
    A --> E[Storage Model]
    C --> F[Return Type]
    C --> G[Parameters]
    E --> H[Standard]
    E --> I[Custom]
```

A function in Ghidra consists of:

**Core Properties**:
- **Name**: Identifier (e.g., `CSWSCreature::ApplyDamage`)
- **Namespace**: Class or module (e.g., `CSWSCreature`)
- **Entry Point**: Starting address (e.g., `0x00401234`)
- **Signature**: Return type + parameter list

**Behavioral Properties**:
- **Calling Convention**: Parameter passing + stack cleanup rules
- **Inline Flag**: Marks function for automatic inlining in callers
- **No Return Flag**: Function never returns (e.g., `ExitProcess`, `abort`)
- **Varargs**: Variable-length parameter list (e.g., `printf`-style)

**Advanced Properties**:
- **Custom Storage**: Override default register/stack allocation
- **Call Fixup**: Special handling for unusual patterns (rare)
- **Thunk**: Trampoline function (JMP to another function)

### Function Boundary Detection

**How Ghidra Identifies Functions**:

1. **Known Entry Points**:
   - PE entry point (WinMain)
   - Exported functions
   - Exception handlers (SEH table)

2. **Call Target Analysis**:
   - Analyze `CALL` instructions → mark targets as functions
   - Follow pointer tables (e.g., vtables, dispatch tables)

3. **Prologue Pattern Recognition**:
   ```asm
   ; Standard MSVC prologue
   PUSH EBP
   MOV EBP, ESP
   SUB ESP, <local_size>  ; Allocate locals
   ```

4. **Return Instruction Scanning**:
   - `RET`, `RET <n>` → marks function end

**Ambiguous Cases**:
- **Tail calls**: `JMP` instead of `CALL` → may not be recognized as function boundary
- **Hand-written assembly**: Non-standard prologue/epilogue
- **Obfuscation**: Fake prologues, indirect jumps

**Manual Function Creation**:
```
Right-click address in Listing → Create Function
Or: Hotkey 'F' at function entry point
```

### Analyzing Function Prologues and Epilogues

**Standard MSVC 2003 Prologue** (KotOR compilation):

```asm
PUSH EBP          ; Save old frame pointer
MOV EBP, ESP      ; Establish new frame pointer
SUB ESP, 0x20     ; Allocate 0x20 bytes for locals
```

**What This Means**:
- Stack frame established
- EBP points to saved return address area
- Locals accessed via `[EBP - offset]`
- Parameters accessed via `[EBP + offset]`

**Standard Epilogue**:

```asm
MOV ESP, EBP      ; Deallocate locals (restore stack pointer)
POP EBP           ; Restore old frame pointer
RET               ; or RET <n> for callee cleanup
```

**Frame Pointer Omission (FPO)**:

Optimized builds may omit EBP:

```asm
; No prologue (relies on ESP-relative addressing)
SUB ESP, 0x10     ; Allocate locals directly
; Locals accessed via [ESP + offset]
```

**Detection Tip**: If decompiler shows strange stack offsets, check if FPO is enabled (look for missing `PUSH EBP/MOV EBP,ESP`).

### Parameter Passing Deep Dive

**The Stack Frame Layout** (stdcall/cdecl grown downward):

```
## Other Code Browser Tools

Beyond the four main panels (Symbol Tree, Data Type Manager, Listing, Decompiler), the Code Browser hosts a collection of auxiliary windows, each with specific analysis purposes.

<img width="640" height="360" alt="frame_0076" src="https://github.com/user-attachments/assets/7b15ae0e-d34e-4a75-8120-87d95b939082" />

*Figure 11: The Code Browser with the Function Call Trees window open. Incoming references (callers) appear in the upper half; outgoing (callees) in the lower.*

### Function Call Trees

**Window → Function Call Trees**

Shows two views for the current function:
- **Incoming calls** (top): every function that calls the selected one — its callers
- **Outgoing calls** (bottom): every function the selected one calls — its callees

Both are expandable trees, so you can click through the caller chain. This is much faster than manually chasing XREFs.

Function Call Trees presents both incoming and outgoing edges for the selected symbol, providing a fast view of call relationships without manual XREF traversal.

### Memory Map

**Window → Memory Map**

Shows the PE section layout — every named memory region, its start address, size, and permissions. For KotOR:

```
Name            Start       Permissions
──────────────  ──────────  ───────────
Headers         00400000    R
.text           00401000    R-X    ← all executable code
.rdata          ~00460000   R      ← read-only data (vtables, strings, constants)
.data           ~00480000   RW     ← global mutable variables
(uninitialized) ~004A0000   RW     ← zero-initialized BSS segment
.rsrc           ~004E0000   R      ← resources (icons, dialogs)
```

The memory map follows a standard PE layout, including executable code (`.text`), read-only constants (`.rdata`), mutable globals (`.data`), uninitialized storage (BSS-equivalent), and resources (`.rsrc`).

Use the Memory Map to find address ranges, then `G` (Go To Address) in the Listing to navigate there.

### Bookmarks

**Window → Bookmarks**

Lets you place named markers at any address for later recall. Useful early in analysis for tagging "investigate later" points.

Bookmarks provide lightweight address tagging for deferred analysis, triage, and investigator handoff.

### Symbol Table

**Window → Symbol Table**

A flat table of every labeled symbol — functions, data labels, entry points, external references. The KotOR repo has roughly **155,000** labeled symbols.

The power is **filtering**. Example:

Applying an undefined-parameter filter yields a focused remediation queue; in this repository snapshot, that queue contains 38 functions.

38 functions with undefined parameters is a manageable work queue. Work through them, fix their signatures, rerun the filter, confirm it's clean.

<img width="640" height="360" alt="frame_0082" src="https://github.com/user-attachments/assets/cfb2bbb9-6f86-4ebb-9aec-51ae8476819c" />

*Figure 12: The Symbol Table filtered to 38 functions — targeted work queue for fixing function signatures.*

### Functions View

**Window → Functions**

Shows all functions with their calling convention, inline flag, signature, and byte size. You can filter and sort by any column. Useful queries:
- All `thiscall` functions (most of the game engine)
- Functions with no name (`FUN_xxxxxxxx`)
- Functions under a certain size (likely inlined stubs)
- Functions marked `inline`

### Jython Console (Deprecated)

**Window → Jython**

An interactive Python shell with Ghidra API access.

In current practice, Jython is treated as legacy tooling, with most scripting work now performed through PyGhidra.

PyGhidra (CPython, modern Python packages, native Ghidra API) replaced Jython.

### Script Manager

**Window → Script Manager**

Lists all Ghidra scripts (Java and Python) available to run. We show a script that fixes constructor return types — Ghidra sometimes assigns `void` to constructors, but they conventionally return the `this` pointer. The script iterates constructors and patches their return type.

A common automation pattern is a script that normalizes constructor typing and applies corrected return metadata where constructor signatures were inferred incorrectly.

---

## [EBP + 0x10] ← Parameter 3
├─ [EBP + 0x0C] ← Parameter 2
├─ [EBP + 0x08] ← Parameter 1
├─ [EBP + 0x04] ← Return address (pushed by CALL)
├─ [EBP + 0x00] ← Saved EBP (pushed by prologue)
├─ [EBP - 0x04] ← Local variable 1
├─ [EBP - 0x08] ← Local variable 2
│  ... more locals ...
└─ [ESP] ← Current stack top
│
Lower addresses
```

**Example**:

```cpp
void Update(float deltaTime);  // Decompiled signature

// In assembly
Update:
    PUSH EBP
    MOV EBP, ESP
    MOV EAX, [EBP + 0x8]  ; Load deltaTime (offset 0x8 → first parameter)
    ; ... function body
    POP EBP
    RET
```

**Why offset 0x8?**
- `[EBP + 0x0]` = saved EBP
- `[EBP + 0x4]` = return address
- `[EBP + 0x8]` = first parameter (deltaTime)

For __thiscall:
- `ECX` holds `this` pointer
- Stack parameters start at `[EBP + 0x8]` (same as other conventions)

This section intentionally focuses on stack-frame mechanics first; additional browser windows (call trees, symbol table, script manager, and related tooling) are covered in [Additional Tools and Resources](#additional-tools-and-resources).

---

## Calling Conventions: x86 Focus

### The Four Main Conventions

```mermaid
flowchart TD
    A[x86 Calling Conventions] --> B[__cdecl]
    A --> C[__stdcall]
    A --> D[__fastcall]
    A --> E[__thiscall]
    B --> F[Caller Cleanup]
    C --> G[Callee Cleanup]
    D --> H[Register Parameters]
    E --> I[this in ECX]
```

### 1. __cdecl (C Declaration)

**Characteristics**:
- **Parameter passing**: Right-to-left on stack
- **Stack cleanup**: Caller's responsibility
- **Return value**: EAX (integers/pointers), ST(0) (floating-point)
- **Use cases**: C functions, variadic functions (`printf`, `scanf`)

**Example from KotOR**:

```cpp
// Function signature
int positive(double* value);  // Returns 1 if *value > 0, else 0

// Decompiled code
int result = positive(&myValue);
```

The `positive` example illustrates `__cdecl`: arguments are stack-passed and the caller is responsible for stack cleanup after return.

<img width="640" height="360" alt="frame_0105" src="https://github.com/user-attachments/assets/12bf0e8e-9863-404c-a941-fa1ca48e7b2f" />

*Figure 13: The `positive` function, an example of the `__cdecl` calling convention where the caller cleans up the stack.*

**Assembly**:

```asm
; Caller side
LEA EAX, [myValue]      ; Load address of myValue
PUSH EAX                ; Push pointer parameter
CALL positive           ; Call function
ADD ESP, 0x4            ; Caller cleans up 4 bytes (one pointer)
MOV [result], EAX       ; Store return value

; positive function
positive:
    PUSH EBP
    MOV EBP, ESP
    MOV EAX, [EBP + 0x8]    ; Load double* parameter
    FLD qword ptr [EAX]     ; Load double into FPU stack
    FLDZ                    ; Push 0.0 onto FPU stack
    FCOMIP ST(0), ST(1)     ; Compare and pop
    SETA AL                 ; Set AL if above (>)
    MOVZX EAX, AL           ; Zero-extend to EAX
    POP EBP
    RET                     ; No stack cleanup (cdecl)
```

**Key Observation**: `RET` has no operand, so caller must clean up. This is visible in `ADD ESP, 0x4` after the call.

**Why cdecl for Variadics?**

Functions like `printf(fmt, ...)` have variable argument counts. The callee doesn't know how many arguments were passed, so it can't clean the stack. Caller cleanup allows this flexibility.

### 2. __stdcall (Standard Call)

**Characteristics**:
- **Parameter passing**: Right-to-left on stack
- **Stack cleanup**: Callee's responsibility
- **Return value**: EAX / ST(0)
- **Use cases**: Windows API (most Win32 functions), many C++ methods

**Example from KotOR**:

```cpp
// Windows API function
HANDLE CreateFileA(LPCSTR filename, DWORD access, ...);
```

**Assembly**:

```asm
; Caller side
PUSH 0                  ; Security attributes
PUSH 3                  ; Creation disposition (OPEN_EXISTING)
PUSH 0                  ; Attributes
PUSH 0                  ; Share mode
PUSH 0x80000000         ; Access (GENERIC_READ)
PUSH offset aFilename   ; Filename string
CALL CreateFileA        ; No cleanup needed (stdcall)
MOV [hFile], EAX        ; Store returned HANDLE

; CreateFileA function (inside kernel32.dll, approximate)
CreateFileA:
    PUSH EBP
    MOV EBP, ESP
    ; ... function body ...
    POP EBP
    RET 0x18               ; Clean up 0x18 bytes (6 params * 4 bytes)
```

**Key Observation**: `RET 0x18` pops 24 bytes off the stack, corresponding to 6 parameters.

**Example**:

In `__stdcall`, the return instruction frequently encodes stack cleanup directly (for example `RET 0x8` for two pointer-sized parameters), making callee cleanup explicit.

**Why stdcall?**

Smaller code size (caller doesn't need cleanup instructions). Win32 API uses stdcall to reduce binary bloat for frequently called functions.

### 3. __fastcall

**Characteristics**:
- **Parameter passing**: First 2 params in ECX, EDX; rest on stack (MSVC convention)
- **Stack cleanup**: Callee's responsibility
- **Return value**: EAX / ST(0)
- **Use cases**: Rare in KotOR (mostly library functions)

**Example**:

```cpp
int __fastcall Add(int a, int b);

// Assembly
MOV ECX, 5        ; First parameter in ECX
MOV EDX, 10       ; Second parameter in EDX
CALL Add          ; Result returned in EAX
```

In heavily optimized code, `__fastcall` usage is limited but where present it relies on register-passed arguments to reduce memory traffic.

**Why Rare?**

Modern compilers prefer inlining for small functions rather than using fastcall. Fastcall was more common in 16-bit era.

### 4. __thiscall (C++ Instance Methods)

**Characteristics**:
- **Parameter passing**: `this` in ECX, others right-to-left on stack
- **Stack cleanup**: Depends on parameter count
  - If 0 stack params: caller cleanup (to allow variadic members)
  - If ≥1 stack params: callee cleanup (like stdcall)
- **Return value**: EAX / ST(0)
- **Use cases**: C++ non-static member functions

**Example**:

```cpp
void CSWSMinigame::Update(float deltaTime);

// Decompiled code
minigame->Update(1.0f / 60.0f);
```

**Assembly**:

```asm
; Caller side
MOV ECX, [minigame]     ; Load 'this' pointer into ECX
PUSH 0x3C888889         ; Push deltaTime (float 1/60 in hex)
CALL CSWSMinigame::Update
; No cleanup needed (thiscall with 1 stack param → callee cleans)

; CSWSMinigame::Update function
Update:
    PUSH EBP
    MOV EBP, ESP
    ; ECX holds 'this'
    MOV [EBP - 0x4], ECX      ; Save 'this' to local variable
    FLD dword ptr [EBP + 0x8]  ; Load deltaTime from stack
    ; ... function body uses 'this' via [EBP - 0x4] ...
    POP EBP
    RET 0x4                    ; Clean up 4 bytes (deltaTime)
```

In the KotOR codebase, `__thiscall` is the dominant calling convention for C++ methods, with the instance pointer (`this`) consistently passed in the `ECX` register.

**Special Case: Zero Stack Parameters**:

```cpp
int CSWSCreature::GetHitPoints();  // No parameters besides 'this'

// Assembly
GetHitPoints:
    PUSH EBP
    MOV EBP, ESP
    ; ECX holds 'this'
    MOV EAX, [ECX + 0x10]  ; Load m_nHitPoints field
    POP EBP
    RET                    ; Caller cleanup (no operand)
```

### Why the Dual Cleanup Behavior?

Allows for variadic member functions (rare but legal in C++). If a member function could have variable parameters, caller must clean up.

### Return Value Conventions

**Integer/Pointer Returns**:
- **8-bit**: AL
- **16-bit**: AX
- **32-bit**: EAX
- **64-bit**: EDX:EAX (high 32 bits in EDX, low 32 bits in EAX)

**Floating-Point Returns**:
- x87 FPU: ST(0) register
- SSE (modern): XMM0 register

**Insight**:

For integer and pointer paths in this codebase, return values are conventionally observed in `EAX`.

**Caveat**: Even `void` functions leave EAX with *some* value (whatever was there last). This residual register state can surface in decompiler artifacts when downstream logic consumes the EAX value despite the function returning void.

**Example**:

```cpp
void DoSomething() {
    // ...
    int temp = CalculateSomething();  // temp ends up in EAX
    // Function ends, EAX still has 'temp' value
}

// Caller
DoSomething();
// If a caller mistypes the return as int, it could (incorrectly) use EAX value
```

This is why `extraout_EAX` artifacts appear when decompiler sees EAX being used after a `void` function call.

---

## Custom Storage and Non-Standard Patterns

### When Custom Storage Is Needed

**Scenario 1: Floating-Point Returns**

**Problem**: x87 FPU uses ST(0) for returns, but standard conventions assume EAX.

**Example**:

```cpp
// Function returning float80 (10-byte extended precision)
float80 ReadFloat();

// Standard __thiscall signature (wrong)
float ReadFloat();  // Assumes 4-byte float returned in EAX

// Correct signature with custom storage
float80 ReadFloat();  // Return storage: ST(0)
```

**Assembly**:

```asm
ReadFloat:
    PUSH EBP
    MOV EBP, ESP
    ; ... compute float ...
    FLD tbyte ptr [result]  ; Load 10-byte float into ST(0)
    POP EBP
    RET
```

**Custom Storage Configuration**:

```
Edit Function Signature → ReadFloat
Return Type: float80
Storage: forced → ST(0)
```

This case requires custom storage because a 10-byte floating-point return cannot be represented in `EAX`; the correct return location is `ST(0)` on the x87 stack.

<img width="640" height="360" alt="frame_0125" src="https://github.com/user-attachments/assets/5f864e43-3bd0-4f99-86db-1c06fd251785" />

*Figure 14: Configuring custom storage for `ReadFloat` to return a 10-byte float in the `ST(0)` register.*

### Scenario 2: Multi-Register Returns

**Problem**: `__ftol` (float-to-long) returns 64-bit value + leaves FPU result.

**Context**: `__ftol` is a MSVC runtime library function converting floating-point to integer.

**Standard Behavior**:
```asm
; Input: ST(0) = floating-point value
; Output: EDX:EAX = signed 64-bit integer
```

**Issue**: Callers often reuse ST(0) *after* the call, causing `extraout_ST0` artifacts.

**Solution**: Custom return structure.

**Custom Storage Definition**:

```c
struct __ftol_result {
    int64_t int_result;   // Storage: EDX:EAX
    float80 float_result; // Storage: ST(0)
};
```

**Signature**:

```
__ftol_result __ftol();

Return Storage:
- int_result: Register pair EDX:EAX
- float_result: Register ST(0)
```

**Impact on Decompile**:

```cpp
// Before custom storage
int64_t value = __ftol();
float80 extraout_ST0;  // Mystery variable
if (extraout_ST0 > 100.0) { ... }

// After custom storage
__ftol_result res = __ftol();
if (res.float_result > 100.0) { ... }  // Much clearer
```

Defining dual-output custom storage (`ST(0)` plus `EDX:EAX`) eliminates synthetic `extraout_ST0` artifacts and accurately models mixed floating-point/integer return behavior.

### Scenario 3: Non-Volatile Register Reuse

**Problem**: Compiler optimizes away register restoration, violating convention.

**Example** (optimizer skips register `CRing` function restoration):

```asm
CRing:
    MOV EAX, [ECX]          ; ECX = this pointer (standard thiscall)
    TEST EAX, EAX           ; Check if null
    JE label_empty_string   ; Jump if null
    RET                     ; Return EAX (pointer to string data)

label_empty_string:
    MOV EAX, offset g_EmptyString
    RET
```

**Issue**: ECX is never modified, so optimizer skips saving/restoring it. But __thiscall declares ECX as volatile (callee can overwrite), so callers don't expect ECX to survive.

**Result**: If caller reuses ECX after call...

```asm
; Caller
MOV ECX, [some_object]
CALL CRing              ; ECX preserved (non-standard)
; Caller expects ECX to be thrashed, but it's not
MOV EDX, [ECX + 0x4]    ; Accesses original ECX value (unexpected)
```

Decompiler sees ECX being used post-call → generates `extraout_ECX`.

**Workaround**:

Option 1: Accept artifact (if decompile is still readable)
Option 2: Custom storage specifying ECX as preserved (nonstandard convention)

When compiler optimization preserves `ECX` across a call site contrary to expected volatility, Ghidra flags this convention drift and emits unstable variable reconstruction.

### Applying Custom Storage

**Workflow**:

1. Identify problematic function (look for `extraout_*` variables in callers)
2. Analyze assembly to determine actual storage usage
3. Edit Function Signature → Return Type tab → Storage dropdown
4. Choose "Custom Storage" and specify registers/stack explicitly

**Registers Available for Custom Storage** (x86):

| Register | Size | Typical Use |
|----------|------|-------------|
| EAX, EBX, ECX, EDX | 32-bit | General purpose |
| ESI, EDI | 32-bit | General purpose |
| ST(0)-ST(7) | 80-bit | FPU stack |
| XMM0-XMM7 | 128-bit | SSE registers (rare in KotOR) |

## Structures and Memory Layout

### C++ Object Memory Layout Fundamentals

**Key Principle**: C++ objects are contiguous memory blocks. Members are laid out sequentially with compiler-controlled padding.

**Simple Example**:

```cpp
class CSWSObject {
    void* __vftable;       // Offset 0x00 (4 bytes)
    uint32_t m_nObjectID;  // Offset 0x04 (4 bytes)
    uint16_t m_nType;      // Offset 0x08 (2 bytes)
    uint16_t m_nPadding;   // Offset 0x0A (2 bytes, alignment)
    // Total size: 0x0C (12 bytes)
};
```

**Memory Visualization**:

```
Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B
        [__vftable___] [m_nObjectID] [Type][Pad]
```

**Field Access**:

```cpp
CSWSObject* obj = ...;
obj->m_nObjectID;  // Compiler generates: MOV EAX, [obj + 0x4]
```

**Decompiled Assembly**:

```asm
MOV ECX, [obj]        ; Load object pointer
MOV EAX, [ECX + 0x4]  ; Access m_nObjectID at offset 0x4
```

If you haven't defined the structure, decompiler shows:

```cpp
iVar1 = *(int *)(obj + 0x4);  // Raw pointer arithmetic
```

After defining structure:

```cpp
iVar1 = obj->m_nObjectID;  // Readable field access
```

### Creating and Editing Structures exercise

To open `CSWSObject`:

1. Data Type Manager → swkotor.exe → CodeTypes → CSWSObject
2. Double-click to open the Structure Editor

**Structure Editor Interface**:

```
┌─ CSWSObject ──────────────────────────────────────────────────────┐
│ Name: CSWSObject                                                   │
│ Description: Base class for all server-side world objects         │
│ Size: 0x2C bytes (44 decimal)                                     │
│                                                                    │
│ [Add] [Insert] [Delete] [Move Up] [Move Down]                     │
│                                                                    │
│ Offset │ DataType              │ Name           │ Comment          │
├────────┼───────────────────────┼────────────────┼──────────────────┤
│ 0x00   │ CSWSObject_vtbl*      │ __vftable      │ Virtual table    │
│ 0x04   │ uint                  │ m_nObjectID    │ Unique identifier│
│ 0x08   │ ushort                │ m_nObjectType  │ Type enum        │
│ 0x0A   │ byte[2]               │ padding        │ Alignment        │
│ 0x0C   │ CExoLocString         │ m_sName        │ Localized name   │
│ 0x20   │ CExoLocString         │ m_sDescription │ Localized desc   │
└────────┴───────────────────────┴────────────────┴──────────────────┘
```

**Operations**:

- **Add Field**: Bottom of structure → "Add" button or right-click → "Insert After"
- **Insert Field**: Select existing field → "Insert Before"
- **Change Type**: Double-click "DataType" cell → dropdown or type name
- **Rename**: Double-click "Name" cell
- **Reorder**: Select field → "Move Up" or "Move Down" (use cautiously—offsets are fixed!)
- **Delete**: Select field → "Delete" button

`CSWSObject` is the base class for all server-side object modeling and serves as a useful reference point for structure-oriented analysis.

**Unknown Fields**:

If you encounter an unknown field during reverse engineering:

```
│ 0x0C   │ undefined4           │ field_0xC      │ ???              │
```

Options:
1. Leave as `undefined4` until you discover its purpose
2. Rename to `unknown_0xC` as placeholder
3. Add todo comment: "// TODO: Investigate usage in GetSomething()"

### Nested Structures

**Example: CExoLocString**:

```cpp
struct CExoLocString {
    uint32_t m_nStringID;  // String table reference
    CExoString m_sString;   // Embedded string object
};

struct CExoString {
    char* m_pBuffer;        // Pointer to character data
    uint32_t m_nLength;     // String length
    uint32_t m_nCapacity;   // Buffer capacity
};
```

**Memory Layout**:

```
CExoLocString:
  +0x00: m_nStringID (4 bytes)
  +0x04: m_sString.m_pBuffer (4 bytes)
  +0x08: m_sString.m_nLength (4 bytes)
  +0x0C: m_sString.m_nCapacity (4 bytes)
Total: 0x10 bytes
```

**Structure Editor View**:

```
│ 0x00   │ uint                 │ m_nStringID    │ TLK string ID    │
│ 0x04   │ CExoString           │ m_sString      │ Embedded string  │
```

**Impact on Decompile**:

```cpp
CExoLocString* name = ...;

// Without nested structure definition
char* text = *(char**)(name + 0x4);

// With nested structure
char* text = name->m_sString.m_pBuffer;
```

// Decompile readability improves ~5x with proper structures.

### Structure Packing and Alignment

**Default MSVC 2003 Rules** (x86 32-bit):

- Structure alignment = alignment of largest member
- Each member aligned to its natural boundary (or pack value, whichever is smaller)
- Padding inserted to satisfy alignment

**Example**:

```cpp
struct Example {
    char a;     // Offset 0x00 (1 byte)
    // 3 bytes padding
    int b;      // Offset 0x04 (4 bytes, aligned to 4)
    char c;     // Offset 0x08 (1 byte)
    // 3 bytes padding (for structure size alignment)
};
// Total size: 0x0C (12 bytes), aligned to 4
```

**Pack Pragmas**:

Code may use:

```cpp
#pragma pack(push, 1)  // Disable padding
struct Packed {
    char a;   // Offset 0x00
    int b;    // Offset 0x01 (no padding!)
    char c;   // Offset 0x05
};  // Size: 0x06 (6 bytes)
#pragma pack(pop)
```

**Detecting Pack State**:

If empirical size doesn't match Ghidra's computed size, suspect pack pragmas. Compare:
- Size from `sizeof()` calls in code
- Size from heap allocations (`malloc(size)`)
- Ghidra's Structure Editor calculated size

**Ghidra Pack Setting**:

Structure Editor → Settings → Packing: (dropdown)
- Default
- Explicit (1, 2, 4, 8, 16)

---

## Virtual Tables (vtables) and C++ Dispatch

### vtable Fundamentals

**Purpose**: Enable runtime polymorphism (virtual functions).

**Mechanism**:
- Each class with virtual functions has a vtable (array of function pointers)
- Each instance has a vftable pointer (first field, offset 0x00) pointing to class vtable
- Virtual function calls: `obj->__vftable[index](obj, ...)`

**Memory Layout**:

```
┌─ Object Instance ─────────┐
│ +0x00: __vftable ────────┼─→ ┌─ vtable ──────────────┐
│ +0x04: m_nField1          │   │ +0x00: &Destructor    │
│ +0x08: m_nField2          │   │ +0x04: &VirtualFunc1  │
│ ...                       │   │ +0x08: &VirtualFunc2  │
└───────────────────────────┘   │ ...                   │
                                └───────────────────────┘
```

**Example**:

```cpp
class Base {
    virtual ~Base();
    virtual void Update();
    virtual void Render();
};

// vtable in .rdata section
Base_vtbl:
    .dword &Base::~Base       // Offset 0x00
    .dword &Base::Update     // Offset 0x04
    .dword &Base::Render      // Offset 0x08
```

### Virtual Function Dispatch in Assembly

**C++ Code**:

```cpp
Base* obj = ...;
obj->Update();
```

**Assembly**:

```asm
MOV ECX, [obj]           ; Load object pointer → ECX (this)
MOV EAX, [ECX]           ; Load __vftable pointer → EAX
CALL dword ptr [EAX + 0x4]  ; Call vtable[1] = Update (offset 0x4)
```

**Decompiled Output** (without vtable typing):

```cpp
(*(code **)(*obj + 0x4))(obj);  // Opaque function pointer call
```

**Decompiled Output** (with vtable typing):

```cpp
obj->__vftable->Update(obj);  // Much clearer
```

### Defining vtables in Ghidra

**Creating vtable Structure**:

1. Identify vtable in .rdata section (array of pointers to functions)
2. Data Type Manager → New → Structure
3. Name: `ClassName_vtbl`
4. Add fields: function pointers

**Example for `CGameObject`**:

```
CGameObject_vtbl:
│ 0x00   │ void (__thiscall *)(CGameObject*, uint) │ Destructor     │
│ 0x04   │ void* (__thiscall *)(CGameObject*)      │ AsObject       │
│ 0x08   │ void* (__thiscall *)(CGameObject*)      │ AsDoor         │
│ 0x0C   │ void* (__thiscall *)(CGameObject*)      │ AsCreature     │
│ 0x10   │ void (__thiscall *)(CGameObject*, float)│ Update         │
│ ...    │ ...                                     │ ...            │
```

This vtable has been partially resolved with explicit method labels (for example `AsObject`, `AsDoor`, `AsArea`, `AsModule`, and `AsCreature`) to improve dispatch readability.

<img width="640" height="360" alt="frame_0155" src="https://github.com/user-attachments/assets/d8490cda-a011-4875-8361-d70925c455cc" />

*Figure 15: The `CGameObject_vtbl` structure, showing the array of function pointers that make up the virtual table.*

**Function Signature Types**:

Each vtable entry is a **function pointer**. To create:

1. Data Type Manager → New → Function Definition
2. Define signature: return type, calling convention, parameters
3. Use this function type in vtable structure

Many entries in vtable structures, such as those seen in `CGameObject_vtbl`, have been explicitly named (for example `AsObject`, `AsDoor`, `AsArea`, `AsModule`, `AsCreature`) to improve dispatch interpretation. This pattern applies broadly:

**AsCreature Example**:

```c
// Function typedef
typedef CSWSCreature* (__thiscall *AsCreature_t)(CGameObject* this);

// vtable entry
struct CGameObject_vtbl {
    ...
    AsCreature_t AsCreature;  // Offset 0x0C
    ...
};
```

### Inheritance and vtable Challenges

**Problem**: Child classes extend parent vtables, but Ghidra lacks native inheritance support.

**Example**:

```cpp
class CGameObject {
    virtual ~CGameObject();
    virtual void Update();
};  // vtable size: 0x08 (2 entries)

class CSWSCreature : public CGameObject {
    virtual ~CSWSCreature();      // Override destructor
    virtual void Update();        // Override Update
    virtual void AddHitPoints();  // New virtual function
};  // vtable size: 0x0C (3 entries)
```

**Memory Layout**:

```
CSWSCreature instance:
  +0x00: __vftable (points to CSWSCreature_vtbl, not CGameObject_vtbl)
  +0x04: CGameObject fields...
  +0x??: CSWSCreature-specific fields...

CSWSCreature_vtbl:
  +0x00: &CSWSCreature::~CSWSCreature  (overridden)
  +0x04: &CSWSCreature::Update         (overridden)
  +0x08: &CSWSCreature::AddHitPoints   (new)
```

**Ghidra's Limitation**:

vtable structure is owned by parent class (`CGameObject_vtbl`). If you extend it to add child entries, it breaks for other child classes.

When inheritance extends vtables beyond the parent-owned definition, Ghidra necessarily leaves child-specific virtual slots under generic names such as `field_<index>_<offset>`.

**Options**:

1. **Accept generic field names**: Live with `field_10_0x8` for child-specific virtuals
2. **Create separate vtable structures**: `CGameObject_vtbl`, `CSWSCreature_vtbl`, `CSWSDoor_vtbl`
   - Con: Duplication, must manually keep shared entries synced
3. **Manual dispatch resolution**: Comments like "// field_0x8 is AddHitPoints for Creatures"

### Resolving Virtual Calls Manually

When you encounter a generic `code` call through a vtable offset (for example `+0x24`), resolve it by identifying the object type and examining the corresponding vtable structure to determine the actual function being called.

**Step-by-Step**:

1. **Identify Call Site**:

```cpp
trackFollower->__vftable->field_9_0x24(trackFollower, param1);
```

This calls vtable offset 0x24.

2. **Determine Object Type**:

```cpp
CSWSTrackFollower* trackFollower = ...;
```

3. **Find vtable for That Type**:

Data Type Manager → CSWSTrackFollower_vtbl (or CGameObject_vtbl if not specialized)

4. **Calculate Offset**:

Offset 0x24 = 36 decimal → 36 / 4 = entry #9 (assuming 4-byte pointers)

5. **Go to vtable in .rdata**:

```
Listing → Go to CSWSTrackFollower_vtbl → Offset 0x24
```

6. **See Function Pointer**:

```asm
.dword 0x00405ABC  ; Points to CSWSTrackFollower::Update
```

7. **Navigate to Function**:

Double-click address → opens `CSWSTrackFollower::Update` in Listing/Decompiler.

8. **Type the vtable Entry**:

Edit vtable structure → offset 0x24 → change from `undefined4` to function signature.

**Result**: All future calls to that virtual function will decompile cleanly.

### Virtual Destructor Nuances

**C++ Standard**: Destructor is always vtable entry #0 (offset 0x00).

**MSVC Complication**: Destructors have multiple flavors:

```cpp
// scalar deleting destructor (most common in vtable)
virtual ~ClassName();  // Returns this pointer, may call delete

// vector deleting destructor
virtual ~ClassName();  // For delete[] (arrays)

// base destructor
~ClassName();  // Just destructor body, no delete
```

In decompiled vtables, you may see:

```
_scalar_deleting_destructor_CSWSCreature
```

This handles both destructor logic and deallocation (`operator delete`).

---

## Template Classes and Container Types

### Template Expansion Problem

**Issue**: C++ templates generate a unique type for each instantiation. `CExoArrayList<int>` and `CExoArrayList<CSWSObject*>` are totally different types to Ghidra.

**Result**: Template instantiations are represented as separate concrete types in Ghidra, which increases duplication for container-heavy binaries. Massive structure duplication in heavily templated codebases.

**Symbol Tree View**:

```
Data Type Manager → swkotor.exe → CodeTypes
├── CExoArrayList<CSWSObject*>
├── CExoArrayList<CItem*>
├── CExoArrayList<CNWSFaction*>
├── CExoArrayList<int>
├── CExoArrayList<uint16>
└── ... (50+ instantiations)
```

### KotOR Container Types

**1. CExoArrayList<T>**

**Purpose**: Dynamic array (similar to `std::vector`).

**Structure**:

```cpp
template<typename T>
struct CExoArrayList {
    T* m_pData;       // Offset 0x00 (pointer to array data)
    int m_nSize;      // Offset 0x04 (current element count)
    int m_nCapacity;  // Offset 0x08 (allocated capacity)
};  // Total size: 0x0C (12 bytes)
```

`CExoArrayList<T>` instances maintain a consistent 12-byte layout: data pointer at `+0x00`, size at `+0x04`, and capacity at `+0x08`. The data pointer is typed to the concrete `T` instantiation.

**Decompiled Access** (with proper typing):

```cpp
CExoArrayList<CSWSObject*> objects = ...;
for (int i = 0; i < objects.m_nSize; i++) {
    CSWSObject* obj = objects.m_pData[i];
    // ...
}
```

**Decompiled Access**:

```cpp
// Without typing
obj = ((CSWSObject**) *(int*)arrayList)[i];

// With typing
obj = objects.m_pData[i];
```

`CExoArrayList<T>` instances follow a consistent 12-byte layout: data pointer at `+0x00`, size at `+0x04`, and capacity at `+0x08`, with the data pointer typed to the concrete `T` instantiation.

<img width="640" height="360" alt="frame_0175" src="https://github.com/user-attachments/assets/72917ad7-e678-4b04-a7d1-fa5952f28315" />

*Figure 16: The numerous instantiations of the `CExoArrayList` template class in the Data Type Manager.*

**Double Pointer Case**:

```cpp
CExoArrayList<CSWSObject**> arrayOfPointers;  // Data is CSWSObject***
```

### 2. CExoLinkedList<T>

**Purpose**: Linked list (like `std::list`).

**Structure**:

```cpp
template<typename T>
struct CExoLinkedList {
    CExoLinkedListInternal* m_pInternal;  // Offset 0x00
};  // Total size: 0x04 (4 bytes)

struct CExoLinkedListInternal {
    CExoLinkedListNode* m_pHead;
    CExoLinkedListNode* m_pTail;
    int m_nCount;
};

struct CExoLinkedListNode {
    void* m_pData;  // Actually T*, but no template support
    CExoLinkedListNode* m_pNext;
    CExoLinkedListNode* m_pPrev;
};
```

**Limitation**: `CExoLinkedList` recovery is limited because the outer wrapper conveys minimal type context; value extraction often requires manual casting.

**Decompiled Access** (messy):

```cpp
node = linkedList->m_pInternal->m_pHead;
while (node != NULL) {
    item = (CSWSItem*)node->m_pData;  // Manual cast required
    // ...
    node = node->m_pNext;
}
```

### 3. CResHelper<T, N>

**Purpose**: Resource helper (manages game resources like models, textures, etc.).

**Structure**:

```cpp
template<typename T, int TypeID>
struct CResHelper {
    T* m_pResource;           // Offset 0x00 (pointer to resource object)
    CRes_vtbl* m_pVTable;     // Offset 0x04 (vtable for resource interface)
    int m_nUnknown;           // Offset 0x08 (unknown field)
    short m_nTypeID;          // Offset 0x0C (resource type ID, e.g., 3000 for layouts)
};  // Total size varies
```

In `CResHelper<T, N>`, the second template argument (`N`) corresponds to a resource type ID. Common values:

| TypeID | Resource Type |
|--------|---------------|
| 2014 | IFO (area info) |
| 3000 | Layout |
| 3001 | BIK (video) |
| 3002 | TPC (texture) |
| 3003 | MDL (model) |

**Usage**:

```cpp
CResHelper<CResLayout, 3000> layoutHelper;
CResLayout* layout = layoutHelper.m_pResource;
```

### 4. funcholder<T>

**Purpose**: Console command callback holder.

**Structure**:

```cpp
template<typename SigType>
struct funcholder {
    void* m_pVTable;       // Offset 0x00
    SigType* m_pFunction;  // Offset 0x04 (function pointer)
};
```

**Signature Variants**:

```cpp
// No parameters
typedef void (__cdecl *VoidFunc)();

// String parameter
typedef void (__cdecl *StringFunc)(const char* command);

// Integer parameter
typedef void (__cdecl *IntFunc)(int value);
```

`funcholder<T>` models console command callbacks as a compact vtable-plus-function carrier, where `T` determines the callback signature.

### 5. SafePointer<T>

**Purpose**: Smart pointer (reference counting or ownership tracking).

**Structure**:

```cpp
template<typename T>
struct SafePointer {
    T* m_pObject;      // Offset 0x00
    int* m_pRefCount;  // Offset 0x04 (shared reference counter)
};  // Size: 0x08
```

`SafePointer` appears in narrower scenarios and is generally lower-priority for analysis. It's less common in heavily analyzed code, present mainly in internal engine patterns.

### Managing Template Duplication

**Strategy 1: Master Template + Typedefs**

Create one "master" generic structure:

```c
struct CExoArrayList {
    void* m_pData;      // Generic pointer
    int m_nSize;
    int m_nCapacity;
};
```

Then use casts:

```cpp
CExoArrayList* arr = ...;
CSWSObject** data = (CSWSObject**)arr->m_pData;
```

**Strategy 2: Accept Duplication**

Fill out each instantiation separately. Tedious but accurate for decompile.

**Strategy 3: Scripting**

Write Ghidra script to auto-generate all needed instantiations from a template definition.

---

## Common Decompiler Artifacts and Anti-Patterns

### Philosophy: Why Artifacts Appear

**Core Insight**:

Decompiler output should be treated as an interpretive layer; validation against the listing remains mandatory for correctness-sensitive conclusions.

Artifacts arise from:
1. **Incomplete type information**: Ghidra guesses based on usage
2. **Optimizer tricks**: Compiler violates conventions or reuses registers
3. **Heuristic limitations**: Pattern recognition fails on edge cases

### 1. extraout_* Variables

**Symptom**: Variables like `extraout_EAX`, `extraout_ECX`, `extraout_ST0` appear unexpectedly.

**Cause**: Decompiler sees a register being used after a function call, but the function's signature doesn't declare that register as a return value.

**Case 1: Missing Return Type**

**Example**:

```cpp
ushort value = ReadWord(stream);  // ReadWord returns ushort
int extraout_EAX = ...;  // Appears mysteriously
if (extraout_EAX > 1000) { ... }  // Logic depends on extraout_EAX
```

This `extraout` artifact is produced by a width mismatch: `ReadWord` returns 16 bits, while downstream logic consumes 32 bits, forcing the decompiler to synthesize a concatenation-style reconstruction from `EAX` state.

<img width="640" height="360" alt="frame_0185" src="https://github.com/user-attachments/assets/b8317f22-50ce-4b4b-921d-ef63ed270372" />

*Figure 17: An `extraout_EAX` variable appearing in the decompiler due to a size mismatch between the return type and the caller's usage.*

**Assembly**:

```asm
CALL ReadWord
; ReadWord returns 2-byte value in AX (lower 16 bits of EAX)
; Upper 16 bits of EAX are undefined (garbage)
CMP EAX, 1000  ; Comparing full EAX (4 bytes), not just AX
```

**Root Cause**: `ReadWord` should return `ushort` (2 bytes), but caller treats EAX as `int` (4 bytes).

**Fix**:

Option 1: Change `ReadWord` return type to `uint` (if all callers use 4 bytes)
Option 2: Accept artifact (if only this caller misuses it)

**Case 2: Wrong Storage (FPU)**

**Example**:

```cpp
float value = ComputeFloat();
float extraout_ST0 = ...;  // Appears
// ... later code uses extraout_ST0
```

**Cause**: `ComputeFloat` returns in ST(0) (FPU stack), not EAX. Decompiler initially types it as EAX return, then sees ST(0) usage → generates extraout.

**Fix**: Custom storage (see [Custom Storage section](#custom-storage-and-non-standard-patterns)).

**Case 3: Optimizer Register Reuse**

**Example** (optimizer skips register `CRing` function restoration):

```cpp
CExoString* str = obj->GetCRing();
int extraout_ECX = ...;  // ECX preserved across call (non-standard)
SomeFunction(extraout_ECX);  // Uses ECX from before GetCRing call
```

**Root Cause**: Optimizer skipped restoring ECX because it wasn't modified, violating __thiscall convention.

**Fix**: Usually accept artifact (fixing requires non-standard calling convention definition, which breaks other callers).

### 2. Stack Parameter Violations

**Symptom**: Function parameters appear to "mutate" mid-function or show aggressive casts.

**Cause**: Compiler reuses parameter stack slots for local variables (optimization).

**Example**:

```cpp
void ProcessMessage(CSWSCreature* creature, uint messageType) {
    // Early in function
    int creatureID = creature->GetID();

    // ... complex logic ...

    // Later in function (param_1 gets overwritten)
    MessageData* msgData = UnpackMessage();  // Writes to param_1's stack location
    msgData->Send();  // Reads from param_1's location

    // Decompiler shows confused typing
    ((MessageData*)creature)->Send();  // Forced cast
}
```

**Assembly**:

```asm
ProcessMessage:
    PUSH EBP
    MOV EBP, ESP
    MOV EAX, [EBP + 0x8]  ; Load creature pointer (param_1)
    ; ... use creature ...

    ; Later in function
    CALL UnpackMessage
    MOV [EBP + 0x8], EAX  ; Overwrite param_1 location with messageData pointer!

    ; Still later
    MOV ECX, [EBP + 0x8]  ; Decompiler thinks this is creature, but it's messageData
    CALL MessageData::Send
```

**Why This Happens**: Optimizer sees that `creature` parameter isn't used after a certain point, so it reclaims that stack slot for a new local variable.

**Decompiler Symptoms**:
- `param_1` appears to change type mid-function
- Heavy casting: `(MessageData*)param_1` when reading reused slot
- Confusion: variable appears to hold multiple unrelated values

Stack parameter violations occur when the optimizer reclaims parameter stack slots for new local variables after the original arguments are exhausted, violating canonical calling-convention assumptions and degrading decompiler clarity.

<img width="640" height="360" alt="frame_0195" src="https://github.com/user-attachments/assets/c1c7ae21-70b4-4b0e-8ba9-3fcf3b054882" />

*Figure 18: A stack parameter violation where `param_1` is overwritten with a `MessageData` pointer, causing the decompiler to emit heavy casts.*

**Fix**: No great solution. Options:

1. **Manual naming**: Rename variable at reuse point to indicate type change
   ```cpp
   // Early in function (rename param_1 to creature)
   int id = creature->GetID();

   // Later in function (rename param_1 to msgData at this line)
   MessageData* msgData = UnpackMessage();  // Actually overwrites creature's stack slot
   msgData->Send();
   ```

2. **Accept confusion**: Comment the violation
   ```cpp
   // WARNING: param_1 stack slot reused for MessageData after line 45
   ```

3. **Use listing for critical analysis**: Decompile becomes unreliable here.

**Frequency**: Very common in optimized builds targeting compact executables. KotOR (MSVC 7.0, release build) does this heavily.

### 3. unaff_* Variables

**Symptom**: Variables like `unaff_EBX`, `unaff_return_address`, `unaff_EBP` appear, seemingly pulled from nowhere.

**Cause**: Decompiler sees a register/stack location being *used* but can't find where it was *written*. "unaff" = "unaffected" (wasn't written in visible code flow).

**Case 1: Untyped vtable Call**

**Example**:

```cpp
void UpdateObjects(CGameObjectList* list) {
    for (int i = 0; i < list->m_nCount; i++) {
        CGameObject* obj = list->m_pObjects[i];

        // Virtual call (decompiler doesn't know signature)
        obj->__vftable->field_10_0x10(obj, deltaTime);  // Unknown function

        // After this call, mysterious unaff_EAX appears
        int unaff_EAX = ...;
        if (unaff_EAX == 0) { ... }
    }
}
```
When a virtual function call occurs at an untyped vtable offset, the decompiler cannot determine return type, parameter list, or register modification rules. If EAX is subsequently used, the decompiler cannot trace its origin → generates `unaff_EAX`.

**Root Cause**: Virtual function at offset 0x10 is untyped. Decompiler doesn't know:
- What it returns
- What parameters it takes
- What registers it modifies

So when EAX is used immediately after, decompiler can't trace its origin → generates `unaff_EAX`.

**Fix**: Type the vtable entry (see [Virtual Tables section](#virtual-tables-vtables-and-c-dispatch)).

**Case 2: Untyped Function Pointer**

```cpp
typedef void (*UnknownFunc)();
UnknownFunc funcPtr = ...;
funcPtr();  // Unknown calling convention

int value = some_register;  // Decompiler doesn't know if funcPtr modified this register
```

**Fix**: Define function signature for `funcPtr`.

**Case 3: Inline Assembly or Hand-Written Code**

Game may include hand-written assembly blocks that don't follow conventions. Decompiler can't understand these.

`unaff_*` variables indicate values flowing into control flow without a recoverable write/restore chain, commonly due to untyped calls, non-standard calling conventions, or incomplete function type information.

<img width="640" height="360" alt="frame_0205" src="https://github.com/user-attachments/assets/8228b468-8350-40da-bc44-f3642f3f617a" />

*Figure 19: An `unaff_EAX` variable appearing after an untyped virtual function call, indicating the decompiler lost track of the register's origin.*

**Fix Strategy**: Trace back to the call that *should* have produced the value. Often it's a vtable call or function pointer call that needs typing.

### 4. Heavy Cast Clutter

**Symptom**: Decompiled code full of casts: `(int)`, `(void*)`, `(ClassName*)`.

**Cause**: Type mismatch between decompiler's inferred types and actual types.

**Example**:

```cpp
// Before typing
void* data = GetData();
int value = *(int*)((char*)data + 0x10);  // Multiple casts

// After typing data as ClassName*
ClassName* data = GetData();
int value = data->m_nValue;  // Clean field access
```

**Common Sources**:
- Void pointers (`void*`) that should be typed
- Generic containers (templates) that lose type info
- Union access patterns

**Fix**: Improve type definitions at the source (structure fields, function returns).

### 5. Concat/Extract Operations

**Symptom**: Decompiler shows `CONCAT22`, `CONCAT44`, or bit extract operations.

**Cause**: Multi-register operations or sub-register access.

**Example (16-bit return in 32-bit context)**:

```cpp
ushort value = ReadWord();
// ReadWord returns AX (16 bits), but caller uses EAX (32 bits)

int fullValue = CONCAT22(extraout_var, value);  // Combine high/low 16 bits
```

**CONCAT Notation**:
- `CONCAT22`: Concatenate two 2-byte values → 4-byte result
- `CONCAT44`: Concatenate two 4-byte values → 8-byte result

**Fix**: Correct return type size mismatch.

### 6. Suspicious Pointer Arithmetic

**Symptom**: Decompiler shows raw pointer math instead of field access.

```cpp
// Bad
int value = *(int*)(obj + 0x10);

// Good
int value = obj->m_nFieldAtOffset0x10;
```

**Cause**: Structure not defined or not applied to variable.

**Fix**: Define structure and retype variable.

---

## Practical Analysis Workflow

### Systematic Analysis Framework

```mermaid
flowchart TD
    A[Research Question] --> B{Known Entry Point?}
    B -->|Yes| C[Navigate to Function]
    B -->|No| D[Symbol Tree Search]
    D --> E[Find Related Symbols]
    E --> C
    C --> F[Analyze Decompile]
    F --> G{Types Available?}
    G -->|No| H[Define Structures]
    H --> I[Apply Types]
    I --> F
    G -->|Yes| J[Understand Logic]
    J --> K{Calls Other Functions?}
    K -->|Yes| L[Follow Call Chain]
    L --> C
    K -->|No| M[Document Findings]
    M --> N{More Questions?}
    N -->|Yes| A
    N -->|No| O[Complete]
```

### Case Study: Understanding Creature Combat

**Goal**: Understand how creature health reduction is implemented in KotOR.

**Step 1: Identify Starting Point**

```
Symbol Tree search: "ApplyDamage"
Results:
- CSWSCreature::ApplyDamage
- CSWSCombatRound::ApplyDamageToTarget
- CombatEngine::ApplyWeaponDamage
```

Choose `CSWSCreature::ApplyDamage` (most specific).

**Step 2: Open Function**

Navigate to `CSWSCreature::ApplyDamage` in Listing + Decompiler.

**Initial Decompiled Output** (before typing):

```cpp
void FUN_00412abc(int* param_1, int param_2, int param_3) {
    int iVar1 = *(int*)(param_1 + 0x40);
    if (param_2 > iVar1) {
        param_2 = iVar1;
    }
    *(int*)(param_1 + 0x40) = iVar1 - param_2;
    FUN_00412def(param_1, param_3);  // Unknown function
}
```

**Observations**:
- `param_1` is likely `this` (first parameter in thiscall)
- Offset 0x40 accessed multiple times → probably important field
- `param_2` looks like damage amount
- `param_3` passed to helper function

**Step 3: Type the Function**

Rename function: `CSWSCreature::ApplyDamage`

Edit signature:
```
void __thiscall ApplyDamage(CSWSCreature* this, int damage, int damageType)
```

**Step 4: Type the Structure**

Offset 0x40 is being read/written as current hit points.

Open `CSWSCreature` structure → find offset 0x40:

```
│ 0x40   │ int  │ m_nCurrentHitPoints │ Current HP │
```

**Step 5: Re-Decompile**

Now output becomes:

```cpp
void CSWSCreature::ApplyDamage(int damage, int damageType) {
    if (damage > this->m_nCurrentHitPoints) {
        damage = this->m_nCurrentHitPoints;  // Cap damage to remaining HP
    }
    this->m_nCurrentHitPoints -= damage;
    FUN_00412def(this, damageType);  // Still unknown
}
```

**Step 6: Follow Call Chain**

Click `FUN_00412def` → jumps to that function.

Decompiled output shows death-related logic (checking HP == 0, playing death animation).

Rename: `TriggerDeathIfNeeded`

**Step 7: Document Findings**

Add clear comments explaining the logic flow. `ApplyDamage` example:

```cpp
// Reduces creature hit points by damage amount, clamped to current HP.
// Triggers death sequence if HP reaches 0.
void CSWSCreature::ApplyDamage(int damage, int damageType) {
    ...
    TriggerDeathIfNeeded(this, damageType);
}
```

**Step 8: Discover Related Functions**

Follow the Call Chain. Look at cross-references to `ApplyDamage` to understand how it integrates into the broader combat system. Analyze callers systematically (depth-first or breadth-first) based on research priorities:
- `CSWSCombatRound::ResolveAttack` → main combat resolver
- `CScriptEffect::ApplyDamageEffect` → script-triggered damage
- `CNWSTrap::OnTrigger` → trap damage

Continue analysis depth-first or breadth-first based on research goals.

---

## Scripting and Automation

### Ghidra Scripting Overview

**Languages Supported**:
- **Java**: Native Ghidra API, most direct access
- **Python (Jython)**: Python 2.7 syntax with Java interop (useful for quick tasks)
- **Python (PyGhidra)**: Python 3, modern approach (recommended for new scripts)

Jython exposes Ghidra's Java API through an interactive Python environment and remains useful for quick ad hoc tasks, although larger automation efforts generally benefit from PyGhidra.

<img width="640" height="360" alt="frame_0085" src="https://github.com/user-attachments/assets/e44fa14c-1976-4aa7-81a4-4c01990482d7" />

*Figure 20: The Jython Console, used for quick scripting and API interaction.*

**Script Manager**: Window → Script Manager

### Quick Jython Examples

**Example 1: Hex Conversion**:

```python
# Quick REPL calculations
>>> 0xDEADBEEF
3735928559
>>> hex(3735928559)
'0xdeadbeef'
```

**Example 2: Accessing Current Program**:

```python
# Get current program
program = currentProgram
print(program.getName())  # "swkotor.exe"

# Get current address
addr = currentAddress
print(addr)  # e.g., "00401234"

# Get function at address
func = getFunctionAt(addr)
print(func.getName())  # e.g., "CSWSCreature::ApplyDamage"
```

**Example 3: Iterating Functions**:

```python
from ghidra.program.model.listing import Function

functionManager = currentProgram.getFunctionManager()

for func in functionManager.getFunctions(True):  # True = forward direction
    if "Creature" in func.getName():
        print(f"{func.getName()} at {func.getEntryPoint()}")
```

**Output**:
```
CSWSCreature::Constructor at 00405000
CSWSCreature::ApplyDamage at 00405100
CSWSCreature::GetHitPoints at 00405200
...
```

### Advanced Script: Fix Constructor Return Types

**Problem**: Constructors sometimes receive incorrect return type annotations during analysis. A practical scripting task is bulk normalization of constructor return typing when analysis heuristics misclassify constructor signatures, e.g. when bulk-fixing constructor signatures to `void`.

Constructors in decompiled code sometimes show wrong return types (should be `void` for C++ constructors).

**Script**:

```python
from ghidra.program.model.symbol import SourceType

functionManager = currentProgram.getFunctionManager()
dataTypeManager = currentProgram.getDataTypeManager()
voidType = dataTypeManager.getDataType("/void")

count = 0
for func in functionManager.getFunctions(True):
    name = func.getName()

    # Detect constructor pattern (name equals class name)
    if "::" in name:
        className = name.split("::")[0]
        methodName = name.split("::")[1]

        if className == methodName:  # Constructor
            # Fix return type to void
            func.setReturnType(voidType, SourceType.ANALYSIS)
            count += 1
            print(f"Fixed: {name}")

print(f"\nTotal constructors fixed: {count}")
```

**Running**:
1. Script Manager → New → Python
2. Paste script
3. Run (green play button or F5)

Output appears in Console window.

### PyGhidra (Modern Python 3)

**Installation**:

```bash
pip install pyghidra
```

**Usage** (from command line):

```python
import pyghidra

# Launch Ghidra in headless mode
pyghidra.start()

# Open project and program
project = pyghidra.open_program("/path/to/project", "swkotor.exe")

# Analyze
from ghidra.program.flatapi import FlatProgramAPI
api = FlatProgramAPI(project)

# Enumerate and analyze functions
for func in api.getCurrentProgram().getFunctionManager().getFunctions(True):
    print(func.getName())

# Close
project.release(api.getCurrentProgram())
```

PyGhidra is the modern approach: Python 3 compatibility, better long-term maintainability, and stronger ecosystem support. Recommended for all new automation scripts.

---

## Additional Tools and Resources

### Code Browser Plugins

**Function Call Trees**:

Window → Function Call Trees

Shows:
- **Incoming Calls**: Functions that call the current function
- **Outgoing Calls**: Functions called by the current function

Useful for understanding call hierarchies and dependency chains.

**Bookmarks**:

Right-click any address → Bookmark → Add

Bookmark types:
- Note (general annotation)
- Info (informational)
- Warning (suspicious code)
- Error (broken/incorrect analysis)

Window → Bookmarks to view all.

### Memory Map

Window → Memory Map

View all memory sections and their properties:
- `.text` (code section)
- `.rdata` (read-only data, constants, vtables)
- `.data` (writable global data)
- `.rsrc` (resources)

Useful for navigating to data sections and understanding binary layout.

### Symbol Table

Window → Symbol Table

Advanced filtering:
- By type (function, label, class, namespace)
- By source (user-defined, imported, analysis)
- By undefined/undefined parameters

**Example**: Find all functions with undefined parameters → fix signatures in batch.

### Instruction Info

Window → Instruction Info (or click instruction → Info)

Provides:
- Detailed operand breakdown (register, memory, immediate values)
- P-code translation (Ghidra's internal representation)
- Register/memory effects and dependencies

Useful for diagnosing why decompiler produces unexpected output at specific instructions.

### External References

**Official Ghidra Resources**:

- **GitHub Repository**: [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)
  - Source code for deep dives
  - [Decompiler documentation](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/Decompiler/src/main/doc/decompileplugin.xml)
  - [Calling convention specs (cspec.xml)](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/Decompiler/src/main/doc/cspec.xml)

- **Official Docs**: [ghidra-sre.org](https://ghidra-sre.org/)
  - [Installation guide](https://htmlpreview.github.io/?https://github.com/NationalSecurityAgency/ghidra/blob/stable/GhidraDocs/InstallationGuide.html)
  - [Cheat sheet](https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/CheatSheet.html)

- **GhidraClass Training**: [GhidraClass exercises](https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs/GhidraClass)

**Community Resources**:

- **Ghidra Book**: "The Ghidra Book" by Chris Eagle and Kara Nance (No Starch Press)
- **YouTube Tutorials**: NSA Cybersecurity, stacksmashing, LiveOverflow
- **Blog Posts**: Ret2 Systems, Trail of Bits, Reverse Engineering Stack Exchange

**KotOR-Specific Resources**:

- **DeadlyStream Forums**: [deadlystream.com](https://deadlystream.com/) (modding community)
- **KotOR Subreddit**: r/kotor
- **xoreos Project**: [xoreos.org](https://xoreos.org/) (open-source BioWare engine reimplementation—useful for understanding engine architecture)

---

## References and Further Reading

### Academic Papers

1. **"Native x86 Decompilation Using Semantics-Preserving Structural Analysis and Iterative Control-Flow Structuring"** - Yakdan et al. (2015)
   - Theoretical foundations for decompilation

2. **"Helping Johnny to Analyze Malware: A Usability-Optimized Decompiler and Malware Analysis User Study"** - Yakdan et al. (2016)
   - Usability research that influenced Ghidra's design

3. **"No More Gotos: Decompilation Using Pattern-Independent Control-Flow Structuring and Semantic-Preserving Transformations"** - Schwartz et al. (2015)
   - Advanced control flow recovery

### Tools That Complement Ghidra

- **IDA Pro**: Commercial competitor, stronger vtable support
- **Binary Ninja**: Modern decompiler with Intermediate Language (IL)
- **Radare2/Cutter**: Open-source reversing framework
- **x64dbg**: Dynamic analysis (runtime debugging)
- **Cheat Engine**: Memory editing and runtime introspection

### Compiler and ABI Documentation

- **MSVC Calling Conventions**: [Microsoft Docs - Calling Conventions](https://docs.microsoft.com/en-us/cpp/cpp/calling-conventions)
- **x86 Instruction Reference**: [Intel® 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- **C++ ABI Documentation**: [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html) (influences MSVC)

### Specific GitHub Links (Ghidra Source)

- **Function Definition Code**: [Function.java](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Framework/SoftwareModeling/src/main/java/ghidra/program/model/listing/Function.java)
- **Decompiler P-code Engine**: [decompile/cpp/](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/Decompiler/src/decompile/cpp)
- **Calling Convention Definitions (x86)**: [x86.cspec](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Processors/x86/data/languages/x86.cspec)
- **MSVC Demangler**: [MDMangDemolisher.java](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/MicrosoftDemangler/src/main/java/mdemangler/MDMang.java)
- **Data Type Manager**: [DataTypeManager.java](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Framework/SoftwareModeling/src/main/java/ghidra/program/model/data/DataTypeManager.java)

---

## Appendix A: Quick Reference

### Common Hotkeys

| Key | Action |
|-----|--------|
| `G` | Go to address |
| `L` | Rename symbol |
| `;` | Edit function signature |
| `Ctrl+Shift+F` | Find references to address |
| `Ctrl+Shift+E` | Set equate (constant → symbolic name) |
| `/` | Add comment |
| `F` | Next function |
| `Shift+F` | Previous function |
| `Ctrl+E` | Edit data type at cursor |

### Register Summary (x86 32-bit)

| Register | Size | Common Use |
|----------|------|------------|
| EAX | 32-bit | Return values, general purpose |
| EBX | 32-bit | General purpose (often callee-saved) |
| ECX | 32-bit | __thiscall `this` pointer, loop counter |
| EDX | 32-bit | General purpose, high 32 bits of 64-bit returns |
| ESI | 32-bit | Source index (string ops), general purpose |
| EDI | 32-bit | Destination index (string ops), general purpose |
| EBP | 32-bit | Frame pointer (base pointer) |
| ESP | 32-bit | Stack pointer |
| EIP | 32-bit | Instruction pointer (not directly accessible) |
| ST(0)-ST(7) | 80-bit | x87 FPU stack registers |

### Common Structure Patterns

**Base Object**:
```cpp
struct ClassBase {
    void* __vftable;  // Always offset 0x00 for polymorphic classes
    // ... fields ...
};
```

**Inherited Object** (composition-based):
```cpp
struct ClassDerived {
    ClassBase parent;  // Parent struct embedded at offset 0x00
    // ... derived fields ...
};
```

**Container (Array List)**:
```cpp
struct CExoArrayList {
    T* m_pData;       // +0x00
    int m_nSize;      // +0x04
    int m_nCapacity;  // +0x08
};  // Size: 0x0C
```

**String**:
```cpp
struct CExoString {
    char* m_pBuffer;   // +0x00
    int m_nLength;     // +0x04
    int m_nCapacity;   // +0x08
};  // Size: 0x0C
```

---

## Appendix B: Troubleshooting Common Issues

### Issue: Decompiler Shows "Unable to Decompile"

**Possible Causes**:
1. Function too large (>10,000 instructions)
2. Indirect jump table not recognized
3. Stack analysis failure

**Solutions**:
- Simplify control flow (manually define switch statements)
- Adjust decompiler timeout (Edit → Tool Options → Decompiler → Analysis time limit)
- Check listing for problematic patterns (hand-written assembly, obfuscation)

### Issue: Structure Size Doesn't Match sizeof Usage

**Possible Causes**:
1. Missing padding
2. Wrong alignment settings
3. Compiler used `#pragma pack`

**Solutions**:
- Add explicit padding fields
- Check Structure Editor → Packing settings
- Compare empirical size (from malloc calls) to computed size

### Issue: Cross-References Missing

**Root Causes**:
1. Indirect call/jump (via register or memory)
2. Dynamic linking (GetProcAddress)
3. Incomplete analysis

**Solutions**:
- Manually create references (Right-click → Add Reference)
- Re-run relevant analyzers (Analysis → Auto Analyze)
- Use "Find Uses Of" in Symbol Table if function is address-taken

---

## Conclusion

Reverse engineering commercial software like KotOR with Ghidra is an iterative, hypothesis-driven process. Success requires:

1. **Patience**: Typing a single large binary can take weeks of careful analysis
2. **Systematic Documentation**: Comment every finding; future-you will forget current insights
3. **Trust the Assembly**: When decompiler output conflicts with listing, trust the listing
4. **Incremental Refinement**: Each structure/function you type improves 10+ other decompile outputs
5. **Community Engagement**: Share findings with modding/RE communities for validation and collaboration

This guide synthesizes practical knowledge from real-world KotOR analysis, Ghidra's technical documentation, and decades of x86 reverse engineering best practices. Apply these techniques systematically, and you'll transform opaque binaries into readable, maintainable pseudo-source code.

**Happy reversing!**

---

*Document version: 1.0 (February 2026)*  
*Scope: Ghidra 11.x/12.x, x86 Windows executables (KotOR focus), reverse engineering best practices*  
*Contributions and improvements welcome*
