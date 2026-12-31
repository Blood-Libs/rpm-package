# Changelog

All notable changes to `rpm_package` (`Blood-Libs/rpm-package`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Binary Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `RpmError` (26 variants), `ByteSpan`,
    checked `u64` arithmetic, power-of-two alignment padding, two's-complement negative
    offset encoding, NUL-terminated string scanning, and fixed 16B/66B field helpers.
- **Official RPM Constants, Types & Flags (`tags.blood`):**
  - Wire constants and librpm sanity limits (`LEAD_SIZE = 96`, `HEADER_MAX_ENTRIES = 65535`,
    `HEADER_MAX_ARRAY_ITEMS = 1048575`, `HEADER_MAX_DATA_SIZE = 256 MiB - 1`).
  - All 10 RPM header data types (`RpmTagType`: `Null`, `Char`, `Int8`, `Int16`, `Int32`,
    `Int64`, `String`, `Bin`, `StringArray`, `I18nString`) with natural alignment metadata.
  - 110+ official Signature (`SIGTAG_*`) and Main Header (`TAG_*`) tag identifiers,
    `DependencyFlags`, `FileFlags`, POSIX `FileMode` / `FileType`, and `DigestAlgorithm`.
- **RPM Lead (`lead.blood`):**
  - 96-byte Lead (`Lead.parse`, `Lead.new`, `Lead.new_truncating`, `Lead.write_to`) with
    strict `0xED 0xAB 0xEE 0xDB` magic validation and `PackageType` (`Binary` / `Source`).
- **RPM Header Structure (`header.blood`):**
  - Zero-copy `@derive(Copy)` `HeaderView.parse` validating magic `0x8E 0xAD 0xE8`, version `1`,
    zero reserved bytes, entry/data limits, non-negative in-bounds offsets, natural alignment
    (`INT16` %2, `INT32` %4, `INT64` %8), and NUL termination of all string tags.
  - Region tag verification (`HeaderView.region_info()` for `HEADERSIGNATURES = 62` and
    `HEADERIMMUTABLE = 63`), `find_entry`, `IndexEntryIter`, and typed zero-copy readers &
    iterators (`get_string`, `get_i18n_string`, `get_bytes`, `get_char`, `get_u8`, `get_u16`,
    `get_u32`, `get_u64`, `iter_string_array`, `iter_u16_array`, `iter_u32_array`, `iter_u64_array`).
- **Zero-Alloc Package View & Streaming Iterators (`package_view.blood`):**
  - `RpmPackageView.parse` separating Lead, 8-byte aligned Signature Header, Main Header, and
    Payload slice in zero heap allocations.
  - Single-pass `FileEntryIter` with O(1) sequential `DIRNAMES` cache, symlink size/target checks,
    digest algorithm length validation, and 64-bit `LONGFILESIZES` support.
  - Zero-alloc `DependencyIter` (`requires`, `provides`, `conflicts`, `obsoletes`, `recommends`,
    `suggests`, `enhances`, `supplements`) and `ChangelogIter`.
- **Canonical `rpmvercmp` & EVR / NEVRA (`evr.blood`):**
  - Byte-for-byte `librpm` / `rpm-version` compatible `rpmvercmp` (`~` pre-release, `^` snapshot,
    leading-zero stripping, numeric > alpha precedence, separator skipping), `EvrView`,
    `compare_evr`, `NevraView`, and `compare_nevra`.
- **Canonical RPM v4 Writer (`writer.blood`):**
  - `RpmHeaderBuilder` (ascending tag sorting, automatic 2/4/8B alignment, duplicate-tag rejection,
    immutable/signature region tag generation, 8-byte signature padding) and `RpmWriter`.
- **Verification Suite (`rpm_tests.blood`, `evr_writer_tests.blood`, `property_tests.blood`):**
  - 40 tests (37 unit/budget tests + 3 `std.Tape` property/fuzz suites) proving
    `@budget(max_heap_allocs: 0)` across full package parsing, file/dep/changelog iteration, and
    `rpmvercmp`, plus zero-trap fuzzing on arbitrary and mutated RPM byte streams.
