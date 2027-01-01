# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Honest limits eliminated: content streams parse into bounded,
  arity/type-checked operator lists (`parse_content_stream`;
  operand-stack/operator/string caps, balanced graphics/text/
  marked-content state, inline images rejected, static errors
  that never echo input) and page text extracts from a whole
  PDF (`extract_text`: page-tree Kids order, inherited
  resources, FlateDecode contents arrays, ToUnicode maps,
  Symbol/ZapfDingbats/WinAnsi decoding). Core fonts subset at
  the encoding level (`Page.subset_font`, `subset_font`,
  `subset_remap_text`): deterministic subset tag, Differences
  naming exactly the used WinAnsi glyphs, and ToUnicode CMaps,
  emitted only when eligibility is proven and otherwise falling
  back to the full core font; no font program exists for the
  14 core fonts, so none is embedded. 38 tests.

- Honest limits eliminated: xref streams are fully decoded
  (pure-Blood FlateDecode inflate -- stored/fixed/dynamic
  Huffman, Adler-32, output caps -- plus TIFF/PNG DecodeParms
  predictors), with `/W`, `/Index`, entry types 0/1/2, `/Prev`
  chains, and hybrid `/XRefStm` validated fail-closed; object
  streams are strictly decoded so a compressed page tree,
  catalog, and Info dictionary resolve (and active content
  inside one is caught); ZapfDingbats maps the complete Adobe
  encoding table instead of ASCII alone. Page counting no
  longer rescans for stream starts per `/Type` (quadratic on
  many-dict files). 33 tests.

- Hardening (QC pass): fail-closed numeric handling (NaN/Inf/huge
  values can no longer panic `fmt` or reach a content stream);
  linear-time text escaping and page assembly with size caps;
  whole-structure JPEG validation (precision, pixel caps, APP14
  CMYK, SOS/scan/EOI, no trailing polyglot data); linear,
  forge-resistant page counting and overflow-checked parsing;
  UTF-16LE/odd-byte metadata, PDFDocEncoding decode, UTF-16BE
  Info writing; exact-token Info fields with indirect values;
  strict `validate` (all xref subsections, generations, trailer
  /Root catalog, trailing-garbage and active-content rejection,
  xref-stream structure); Symbol/ZapfDingbats text encoding;
  atomic `save`; 64 MiB input cap. CI actions pinned by SHA.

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
