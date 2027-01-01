# `spirv_wire` — Pure Blood Zero-Alloc Khronos SPIR-V 1.0–1.6 Binary Shader IR Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/spirv-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/spirv-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/spirv-wire@v0.1.0 --name spirv_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/spirv-wire/](https://blood-libs.github.io/spirv-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.060 ms | 1.281 ms | **Blood 21.44× faster** |
| WASM32 `Oz` gz | 2.2 KiB | 68.9 KiB | -97% |
| Native ELF / RSS | 145.0 KiB / 1848 KiB | 657.2 KiB / 2688 KiB | -78% ELF |
| LLVM Tests | 28/28 passed (1.05s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec, disassembler, structural §2.4 validator, and canonical
module builder for **Khronos SPIR-V 1.0–1.6** shader intermediate representation (**Vulkan,
WebGPU, OpenGL, OpenCL**) in pure **Blood `v0.0.26`**, inspired by `gfx-rs/rspirv`
(`rspirv 0.13.0+sdk-1.4.341.0` + `spirv 0.4.0+sdk-1.4.341.0`).

Core capabilities:

- **Zero-Alloc Header & Endianness (`header.blood`):**
  - Parses 5-word (20-byte) SPIR-V headers over `[u8]` (`SpirvHeader.parse_bytes`) and `[u32]`
    (`SpirvHeader.parse_words`) with automatic **Little-Endian (`0x07230203`) and Big-Endian
    (`0x03022307`)** detection, SPIR-V version `1.0`..`1.6` checks, registered generator tool name
    decoding (`rspirv`, `Glslang`, `Shaderc`, `Naga`, `Tint`, `Slang`, etc.), `bound`, `schema == 0`,
    and strict 4-byte length alignment.
- **Zero-Alloc Instruction Stream & O(1) Opcode Tables (`inst.blood`, `opcodes.blood`):**
  - `@derive(Copy)` `SpirvModuleView`, `InstIter`, `InstView`, `OperandCursor`, and
    `SpirvStringView` over `[u8]`, plus `[u32]` views (`SpirvWordsView`, `WordInstIter`,
    `WordInstView`) with strict `word_count >= 1` and anti-OOB validation.
  - **348 official core SPIR-V 1.0–1.6 opcodes** backed by a compact 404-byte O(1) metadata table
    (`known`, `has_result_type`, `has_result_id`, `is_terminator`, `section_tag`) and full
    mnemonic lookup (`opcode_name`), plus all 81 `GLSL.std.450` extended instruction names.
  - Zero-allocation decoders for NUL-terminated 4-byte-word-padded UTF-8 strings (in both LE and BE
    streams, with strict zero-padding and RFC 3629 UTF-8 checks), 32/64-bit integers, IEEE-754
    `f32`/`f64`, and typed SPIR-V operand enums (`SourceLanguage`, `ExecutionModel`,
    `AddressingModel`, `MemoryModel`, `ExecutionMode`, `StorageClass`, `Dim`, `ImageFormat`,
    `Decoration`, `Capability`, `BuiltIn`).
- **Structural §2.4 Validator (`validate.blood`):**
  - Validates all 11 canonical SPIR-V §2.4 logical sections (Capabilities → Extensions →
    ExtInstImports → single MemoryModel → EntryPoints → ExecutionModes → Debug 7a/7b/7c →
    Annotations → Types/Constants/Globals → Function Declarations → Function Definitions),
    enforces `0 < result_id < bound`, `0 < result_type < bound`, SSA uniqueness (O(1) bitset with
    `Set<u32>` fallback for huge bounds to prevent DoS), embedded string validity, and balanced
    `OpFunction`/`OpFunctionParameter`/`OpLabel`/terminator/`OpFunctionEnd` CFG structure.
  - Also provides `validate_structure_zero_alloc` proven under `@budget(max_heap_allocs: 0)`.
- **Canonical Module Builder (`writer.blood`) & Text Disassembler (`disasm.blood`):**
  - Section-buffered `SpirvBuilder` producing valid SPIR-V 1.0–1.6 modules in LE bytes, BE bytes,
    or `[u32]` words with automatic `bound` tracking — directly readable by `rspirv`.
  - `disassemble_module` / `disassemble_view` emitting `spirv-dis`-style human-readable text with
    type-aware `OpConstant` formatting and symbolic `GLSL.std.450` names.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation streaming:** `SpirvModuleView`, `InstIter`, `InstView`, `OperandCursor`,
  `SpirvStringView`, `SpirvWordsView`, and `validate_structure_zero_alloc` perform **0 heap
  allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests and across the full 245 KiB
  16-shader benchmark fixture in the Blood BIR VM.

## Installation

Add `spirv_wire` to your `package.blood`:

```blood
Package {
    name: "my_shader_pipeline"
    src: "."
    deps: [
        Dep { name: "spirv_wire", git: "https://github.com/Blood-Libs/spirv-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc SPIR-V Binary Inspection (LE & BE)

```blood
let view: spirv_wire.SpirvModuleView = spirv_wire.SpirvModuleView.parse(spv_bytes)?
let hdr: spirv_wire.SpirvHeader = view.header

let it: spirv_wire.InstIter = view.instructions()
loop {
    let .Some(inst) = it.next()? else { break }
    let info: spirv_wire.OpcodeInfo = inst.info()
    if inst.opcode == spirv_wire.OP_ENTRY_POINT {
        let cur: spirv_wire.OperandCursor = inst.operands()
        let stage: spirv_wire.ExecutionModel = cur.next_execution_model()?
        let fn_id: u32 = cur.next_id()?
        let name: spirv_wire.SpirvStringView = cur.next_string()?
        let _ = (hdr.version_minor, info.known, stage, fn_id, name.len())
    }
}
```

### Building, Validating & Disassembling a Vertex Shader

```blood
let b: spirv_wire.SpirvBuilder = spirv_wire.SpirvBuilder.new()
b.capability(.Shader)
let _ = b.ext_inst_import("GLSL.std.450")?
b.memory_model(.Logical, .GLSL450)

let void_t: u32 = b.type_void()
let fn_t: u32 = b.type_function(void_t, [])?
let main_fn: u32 = b.begin_function(void_t, spirv_wire.FUNC_CTRL_NONE, fn_t)?
let _ = b.begin_block()?
b.ret()?
b.end_function()?

b.entry_point(.Vertex, main_fn, "main", [])?
b.name(main_fn, "main")?

let spv_bytes: Vec<u8> = b.finish_bytes()?
let report: spirv_wire.ValidationReport = spirv_wire.validate_module(spv_bytes.view_of())?
let text: str = spirv_wire.disassemble_module(spv_bytes.view_of())?
let _ = (report.instruction_count, text)
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `SpirvError` taxonomy + byte-swap & slice helpers |
| `header.blood` | `SpirvHeader`, `Endianness` (LE & BE auto-detection), version `1.0`..`1.6`, generator names, LE/BE encoders |
| `opcodes.blood` | 348 core SPIR-V opcodes, 404-byte O(1) metadata table (`OpcodeInfo`), `opcode_name`, 11 typed operand enums, bitmasks, 81 `GLSL.std.450` names |
| `inst.blood` | Zero-alloc `SpirvModuleView`, `InstIter`, `InstView`, `OperandCursor`, `SpirvStringView` (LE/BE UTF-8), plus `[u32]` `SpirvWordsView`/`WordInstIter` |
| `validate.blood` | Full SPIR-V §2.4 section-order, ID-bound, SSA uniqueness, string, and CFG validator (`validate_module`, `validate_view`, `validate_structure_zero_alloc`) |
| `writer.blood` | Section-buffered `SpirvBuilder` emitting canonical §2.4 SPIR-V 1.0–1.6 modules (LE bytes, BE bytes, `[u32]` words) |
| `disasm.blood` | `spirv-dis`-style text disassembler (`disassemble_module`, `disassemble_view`) with type-aware constants and `GLSL.std.450` names |
| `header_inst_tests.blood` | 11 unit tests: LE/BE headers & words, `word_count == 0`/truncation, 1–4B UTF-8 padding & invalid UTF-8, numeric literals, enums, exact `rspirv` wire vectors |
| `validate_writer_tests.blood` | 13 unit tests: Vertex/Fragment PBR/Compute shaders, all 11 §2.4 sections, exact `rspirv` assemble parity, `OpSwitch`/`OpPhi`/`OpSelect`, every validator & builder error path |
| `property_tests.blood` | 4 tests: `@budget(max_heap_allocs: 0)` proofs (LE, BE, `[u32]`), `std.Tape` builder round-trip property tests, and zero-trap fuzzing on bytes & words |

## Feature Parity vs Upstream (`gfx-rs/rspirv` `0.13.0+sdk-1.4.341.0`)

| Feature | Status | Notes |
|---|---|---|
| SPIR-V 1.0–1.6 Header (Little-Endian) | Full | Magic `0x07230203`, version `1.0`..`1.6`, generator, bound, schema |
| Automatic Big-Endian SPIR-V Decoding & Encoding | Beyond upstream | `rspirv` returns `State::EndiannessUnsupported` on Big-Endian streams; `spirv_wire` decodes and validates both LE & BE with zero allocations |
| Zero-Alloc Instruction Stream (`[u8]` & `[u32]`) | Beyond upstream | `rspirv::dr::load_bytes` allocates `Module`, `Vec<Instruction>`, `Vec<Operand>`, `String`s, and `HashMap`; `spirv_wire` streams with 0 heap allocations (`@budget(max_heap_allocs: 0)`) |
| Core Opcode & Operand Enum Tables | Core complete (348 opcodes) | O(1) 404-byte table covering all core SPIR-V 1.0–1.6 opcodes + 11 core operand enums + 81 `GLSL.std.450` ops; vendor-specific extension opcodes (`>403`) can be allowed via `ValidationOptions { reject_unknown_opcodes: false }` |
| §2.4 Structural & SSA Uniqueness Validator | Beyond upstream | `rspirv::dr::Loader` checks function/block nesting; `spirv_wire` also enforces §2.4 monotonic section ordering, `0 < id < bound`, SSA duplicate detection, and strict string padding |
| Canonical Module Builder (`SpirvBuilder`) | Core complete | Section-buffered builder covering shader types, constants, globals, annotations, debug names, and structured CFG; assembles bit-for-bit compatible with `rspirv` |
| Text Disassembler (`disassemble_module`) | Core complete | `spirv-dis`-style disassembly with type-aware `OpConstant` formatting and `GLSL.std.450` symbolic op names |
| Structured Representation (`sr`) / Optimizer Passes | Out of scope (v0.1) | Wire codec, validator, builder, and disassembler focus |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rspirv` 0.13.0+sdk-1.4.341.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4096094621190076407`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 190-spirv-wire Benchmark Workload (Khronos SPIR-V 1.5 Binary Shader IR)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.060 ms/call | 1.281 ms/call | **Blood 21.44× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1848 KiB | 2688 KiB | -31% |
| **Native ELF binary** (stripped release) | 145.0 KiB | 657.2 KiB | -78% |
| **Release build time** (cold) | 1.5s | 14.5s | 9.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.068 ms/call | 2.193 ms/call | **Blood 32.33× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 5.8 KiB / **2.7 KiB** | 265.2 KiB / 70.1 KiB | -96% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 3.8 KiB / **2.2 KiB** | 212.5 KiB / 68.9 KiB | -97% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (1.05s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 21.44× faster natively** (`0.060 ms` vs `1.281 ms`) and **Blood is 32.33× faster in WASM32** (-97% `Oz` gz), with `0 unsafe`, `caps: []`, -78% native ELF, and -31% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the Apache License, Version 2.0 (`LICENSE`). See `NOTICE.md` for upstream attributions.
