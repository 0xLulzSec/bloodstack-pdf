# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

## [0.1.2] - 2027-01-02

### Changed

- Workspace toolchain pin moved from Blood 0.0.29 to Blood 0.0.30; package patch version bumped for the 0.0.30 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.1] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.0] - 2026-12-31

- Audit fix: UTF-16BE metadata surrogate pairs decode to astral
  characters (lone surrogates become U+FFFD) instead of erasing
  the whole value; WinAnsi encoding/decoding covers the full
  0x80..0x9F punctuation table in both directions; `jpeg_info`
  skips 0xFF fill bytes before marker codes, refuses SOS/EOI
  before a frame segment, and validates SOF length against the
  component count.

- Priv-sealing audit: `Color`/`Image`/`Page`/`Document`/`PdfInfo`
  fields are now explicit `pub` (bare fields were effectively
  public). No behaviour or API change; these are consumer-built
  config/record literals, not sealed state.

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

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

### Known limitations

- The parser is basic by design: header version, page count,
  document-info metadata, and structural validation — not a full
  content-stream interpreter or editor.
- Text uses the 14 core fonts with WinAnsi encoding (no embedded-font
  subsetting), images embed as JPEG `DCTDecode` only, and output is
  PDF 1.4 with a classic cross-reference table.

Tested with Blood toolchain 0.0.28.
