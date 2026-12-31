# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.0] - 2026-12-31

### Added

- PDF 1.4 writer: multi-page documents (A4, Letter, A5, Legal, custom
  sizes), document-info metadata, and a classic cross-reference table
  with byte-exact object offsets.
- The 14 core fonts with WinAnsi text encoding and automatic escaping;
  single-line, centered, and multi-line text, plus width estimation.
- Vector drawing: lines, stroked/filled rectangles, and circles, with
  RGB colors.
- JPEG embedding as `DCTDecode` XObjects (gray, RGB, CMYK), with frame
  parsing for pixel dimensions and component count.
- Basic parser: header version, page count, and document-info
  metadata from literal or hex strings, including UTF-16BE values.
- Structural validator for header, EOF marker, `startxref`, and xref
  offsets.

Tested with Blood toolchain 0.0.28.
