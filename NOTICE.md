# NOTICE

`spirv_wire` (`Blood-Libs/spirv-wire`) is an independent, clean-room pure Blood implementation of
a Khronos SPIR-V 1.0–1.6 binary shader IR codec, zero-allocation instruction stream reader,
structural §2.4 validator, canonical module builder, and `spirv-dis`-style text disassembler.

## Upstream Reference Studied

- **Project:** `gfx-rs/rspirv` (crates `rspirv 0.13.0+sdk-1.4.341.0` and `spirv 0.4.0+sdk-1.4.341.0`)
  - **Repository:** <https://github.com/gfx-rs/rspirv>
  - **Commit SHA studied:** `7e6f38e1cf4b787a4d38409272c8c9f30541f0fd` (matches crates.io `rspirv 0.13.0+sdk-1.4.341.0` and `spirv 0.4.0+sdk-1.4.341.0`)
  - **Original Authors:** Lei Zhang (`antiagainst`) and `gfx-rs/rspirv` contributors
  - **Original License:** `Apache-2.0`

## Specifications Implemented

- **Khronos SPIR-V Specification v1.0–v1.6 (Unified 1.6 Revision 4):**
  - 5-word (20-byte) module header (`magic = 0x07230203`, automatic Little-Endian & Big-Endian
    detection, version `1.0`..`1.6`, generator magic, exclusive SSA `bound`, `schema == 0`,
    4-byte alignment).
  - Binary instruction encoding (`(word_count << 16) | opcode`, `word_count >= 1`, anti-OOB
    bounds checks), 348 official core SPIR-V opcodes (`0..=403` + `OpTerminateInvocation`,
    `OpDemoteToHelperInvocation`, `OpDecorateString`, `OpMemberDecorateString`), and typed
    SPIR-V operand enums (`SourceLanguage`, `ExecutionModel`, `AddressingModel`, `MemoryModel`,
    `ExecutionMode`, `StorageClass`, `Dim`, `ImageFormat`, `Decoration`, `Capability`, `BuiltIn`,
    control/memory bitmasks, and all 81 `GLSL.std.450` extended instruction names).
  - NUL-terminated, 4-byte-word-padded UTF-8 literal string encoding/decoding (strict trailing
    zero padding and RFC 3629 UTF-8 validation in both Little-Endian and Big-Endian streams).
  - SPIR-V §2.4 Logical Layout of a Module (11 canonical sections, single `OpMemoryModel`,
    `0 < result_id < bound`, SSA uniqueness, function declaration/definition ordering,
    balanced `OpFunction`/`OpFunctionParameter`/`OpLabel`/terminator/`OpFunctionEnd`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
