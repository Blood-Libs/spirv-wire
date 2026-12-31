# Changelog

All notable changes to `spirv_wire` (`Blood-Libs/spirv-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Endianness Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `SpirvError` covering header validation, unaligned
    lengths, `word_count == 0`, truncated instructions, out-of-bounds operands, UTF-8 string
    termination/padding/encoding errors, enum discriminants, §2.4 section ordering, SSA ID bounds
    and duplicate IDs, CFG/function balance, and builder state errors.
- **SPIR-V 1.0–1.6 Header Codec (`header.blood`):**
  - Zero-allocation `SpirvHeader.parse_bytes` (`[u8]`) and `SpirvHeader.parse_words` (`[u32]`) with
    automatic Little-Endian (`0x07230203`) and Big-Endian (`0x03022307`) detection, version
    `1.0`..`1.6` checks, `schema == 0`, generator tool ID/version/name decoding, and LE/BE
    serializers.
- **Official SPIR-V Core Opcode & Enum Tables (`opcodes.blood`):**
  - 348 official Khronos SPIR-V 1.0–1.6 core opcodes (`0..=403` plus `OpTerminateInvocation`,
    `OpDemoteToHelperInvocation`, `OpDecorateString`, `OpMemberDecorateString`), packed into a
    404-byte O(1) zero-allocation metadata table (`lookup_opcode_info`: `known`, `has_result_type`,
    `has_result_id`, `is_terminator`, `section_tag`) and `opcode_name`.
  - Complete typed zero-allocation SPIR-V operand enums: `SourceLanguage`, `ExecutionModel`,
    `AddressingModel`, `MemoryModel`, `ExecutionMode`, `StorageClass`, `Dim`, `ImageFormat` (all
    42 core formats), `Decoration`, `Capability`, `BuiltIn`, control/memory bitmasks, and all 81
    `GLSL.std.450` extended instruction names.
- **Zero-Allocation Instruction Stream (`inst.blood`):**
  - `@derive(Copy)` `SpirvModuleView`, `InstIter`, `InstView`, `OperandCursor`, and
    `SpirvStringView` over `[u8]`, plus `[u32]` word-slice views (`SpirvWordsView`,
    `WordInstIter`, `WordInstView`).
  - Zero-allocation decoding of 32/64-bit signed/unsigned integers, IEEE-754 `f32`/`f64`, all
    typed enums, and NUL-terminated 4-byte-padded UTF-8 strings in both Little-Endian and
    Big-Endian streams.
- **Structural Validator & §2.4 Section Order Checker (`validate.blood`):**
  - `validate_module` / `validate_view` / `validate_view_with` checking all 11 canonical §2.4
    sections (including Debug 7a→7b→7c and Function Declarations→Definitions), single
    `OpMemoryModel`, `0 < result_id < bound`, `0 < result_type < bound`, SSA uniqueness (O(1)
    compact bitset with `Set<u32>` fallback for huge bounds), embedded UTF-8 strings, and balanced
    `OpFunction`/`OpFunctionParameter`/`OpLabel`/terminator/`OpFunctionEnd` CFG structure.
  - `validate_structure_zero_alloc` providing `@budget(max_heap_allocs: 0)` structural and CFG
    validation.
- **Canonical Module Builder (`writer.blood`) & Text Disassembler (`disasm.blood`):**
  - Section-ordered `SpirvBuilder` generating valid SPIR-V 1.0–1.6 modules in LE bytes, BE bytes,
    or `[u32]` words with automatic `bound` tracking, readable by `rspirv`.
  - `disassemble_module` / `disassemble_view` producing `spirv-dis`-style human-readable text with
    type-aware `OpConstant` formatting and symbolic `GLSL.std.450` extended instruction names.
- **Verification Suite (`header_inst_tests.blood`, `validate_writer_tests.blood`, `property_tests.blood`):**
  - 28 tests covering LE & BE headers/streams, all 4 UTF-8 string padding widths (1–4B) and invalid
    UTF-8 rejection, exact `rspirv` wire/assemble vectors, complete Vertex/Fragment PBR/Compute
    shaders, all 11 §2.4 sections, every validator error variant, `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` randomized builder round-trips, and zero-trap fuzzing.
