# NOTICE

`rpm_package` (`Blood-Libs/rpm-package`) is an independent, clean-room pure Blood
implementation of the Linux RPM v3 / v4 binary package format (Lead 96B, Signature
Header with 8-byte alignment padding, Main Header, all 10 RPM header data types,
immutable/signature region tags, 110+ official tags, file & dependency iterators,
canonical `rpmvercmp` / EVR / NEVRA comparison, and canonical RPM v4 writer).

## Upstream Reference Studied

- **Project:** `rpm-rs` (`rpm` crate)
- **Repository:** <https://github.com/rpm-rs/rpm>
- **Repository Commit SHA studied:** `4bfbf7a179e85efb7ebdd4bbaba091c510cf4e1d` (plus crates.io tarball `rpm 0.30.2` and `rpm-version 0.5.0`)
- **Rust crate benchmarked:** `rpm` `0.30.2` (crates.io, `default-features = false`)
- **Original Authors & Contributors:** René Richter, Bernhard Schuster, Daniel Alley, and the `rpm-rs` contributors
- **Original License:** Dual-licensed under Apache-2.0 OR MIT

## Standards & Specifications Implemented

- **Linux Standard Base (LSB) Core Specification — RPM Package File Format (v3.0 / v4.x)**
  and **rpm.org Header / Signature / Immutable Region / `rpmvercmp` Specifications:**
  Lead (96 bytes, magic `0xED 0xAB 0xEE 0xDB`), Header Structure (magic `0x8E 0xAD 0xE8 0x01`,
  16-byte index entries, aligned data store, 8-byte signature header alignment padding),
  Header Region Tags (`HEADERSIGNATURES = 62`, `HEADERIMMUTABLE = 63`), and canonical
  RPM EVR version comparison (`~` pre-release and `^` post-release snapshot operators).
  <https://rpm-software-management.github.io/rpm/manual/format.html>

This repository contains no code copied verbatim from `rpm-rs`; all Blood source files
are original clean-room implementations written to conform byte-for-byte with the RPM
binary specification and are licensed under the Apache License, Version 2.0 (see `LICENSE`).
