# bloodstack-pdf

A PDF writer and basic parser in **pure Blood Lang**. Multi-page
documents, the 14 core fonts, text, lines, rectangles, circles, and
JPEG images embedded as `DCTDecode` XObjects. No FFI, no
dependencies: one Blood package, one binary.

Output is PDF 1.4 with a classic cross-reference table. Object
offsets are computed from the assembled bytes, so every xref entry
lands exactly on its `N 0 obj` header — the test suite verifies
this, including for a 25-page document.

## Install

No release tag exists yet for this package (local development version 0.1.0), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_pdf", source: .Path { path: "../bloodstack-pdf" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-pdf` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-pdf"]
    toolchain: "0.0.28"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-pdf/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.

## Quick start

```blood
namespace app

pub fn main() needs { std.sys.Fs, std.sys.Stdio } fails { std.sys.IoError } {
    let doc = bloodstack_pdf.Document.new()
    doc.set_title("Quarterly report")
    doc.set_author("Ana")

    let page = bloodstack_pdf.Page.a4()
    page.text(48.0, 790.0, .HelveticaBold, 22.0, bloodstack_pdf.black(), "Quarterly report")
    page.line(48.0, 772.0, 547.0, 772.0, 1.5, bloodstack_pdf.orange())
    page.text_block(48.0, 740.0, .TimesRoman, 12.0, 17.0, bloodstack_pdf.black(),
        "Revenue grew in every region.\nDetails follow on page two.")
    doc.add_page(page)

    doc.save("report.pdf")?
    std.sys.Stdio.write_out("wrote report.pdf\n")?
}
```

Coordinates are PDF points (1/72 inch), origin at the bottom-left
of the page, y growing upward. Text positions give the baseline.

## Pages

| Constructor | Size (pt) |
|---|---|
| `Page.a4()` | 595.28 × 841.89 |
| `Page.letter()` | 612 × 792 |
| `Page.a5()` | 419.53 × 595.28 |
| `Page.legal()` | 612 × 1008 |
| `Page.new(w, h)` | custom |

A document with no pages still serializes to a valid file with one
blank A4 page.

## Text and fonts

All 14 core fonts are available as `Font` variants — no font files
to embed, every reader supplies them:

`.Helvetica`, `.HelveticaBold`, `.HelveticaOblique`,
`.HelveticaBoldOblique`, `.TimesRoman`, `.TimesBold`, `.TimesItalic`,
`.TimesBoldItalic`, `.Courier`, `.CourierBold`, `.CourierOblique`,
`.CourierBoldOblique`, `.Symbol`, `.ZapfDingbats`.

Only fonts a page actually uses are declared in its resources.

```blood
page.text(x, y, font, size, color, "one line")
page.text_centered(cx, y, font, size, color, "centered on cx")
page.text_block(x, y, font, size, leading, color, "line one\nline two")
```

Parentheses and backslashes are escaped automatically. Text is
encoded as WinAnsi: Latin-1 characters (é, ü, ñ, …) and common
typographic punctuation (—, –, “ ”, ‘ ’, …) map to their WinAnsi
slots; other code points render as `?`. Symbol text maps Greek
letters and common math symbols to the Symbol encoding, and
ZapfDingbats maps the full Adobe ZapfDingbats encoding
(✓, ❤, ①, ➔, bracket ornaments, circled digits, arrows;
variation selectors are dropped), with ASCII pictographic
codes still passing through. Drawing calls
with non-finite (NaN/Inf) or out-of-range geometry are dropped
instead of emitting invalid operators; page sizes are clamped to
the PDF user-space limit (14400 pt per side).

`text_width(font, size, s)` estimates rendered width in points —
exact for Courier, a per-character average for the proportional
families, enough for centering and rough layout.

## Shapes and color

```blood
page.line(x1, y1, x2, y2, width, color)
page.rect_stroke(x, y, w, h, width, color)
page.rect_fill(x, y, w, h, color)
page.rect_fill_stroke(x, y, w, h, width, fill, stroke)
page.circle_stroke(cx, cy, r, width, color)
page.circle_fill(cx, cy, r, color)
```

Colors are `rgb(r, g, b)` with components in `0.0..1.0` (clamped),
plus `gray(v)`, `black()`, `white()`, `red()`, `green()`, `blue()`
and `orange()`.

## Images

JPEG bytes embed directly — the compressed stream is copied into
the file untouched as a `DCTDecode` XObject, so embedding costs no
re-encoding:

```blood
let placed = page.image(jpeg_bytes, x, y, width, height)
```

The image is scaled to the given rectangle. Pixel dimensions and
component count come from the JPEG frame segment (`jpeg_info`
exposes them); gray, RGB and CMYK JPEGs map to `DeviceGray`,
`DeviceRGB` and `DeviceCMYK`. JPEGs are validated whole before
embedding: 8-bit precision, dimension/pixel caps, Adobe APP14
transform consistency for CMYK, at least one scan, and an EOI
that ends the data exactly (trailing payload is rejected, never
embedded). Invalid JPEG data returns an error instead of
producing a broken file. `bytes_from_hex` decodes hex strings,
handy for embedding small images in source.

## Metadata and output

```blood
doc.set_title("...")     doc.set_subject("...")
doc.set_author("...")    doc.set_keywords("...")
doc.set_creator("...")   // producer defaults to bloodstack-pdf
let bytes = doc.to_bytes()
doc.save("out.pdf")?     // needs { std.sys.Fs }; atomic replace
```

## Parsing

`parse(bytes)` reads back the essentials of an existing PDF:

```blood
let info = bloodstack_pdf.parse(bytes)   // Result<PdfInfo, str>
// info.version, info.page_count
// info.title, info.author, info.subject,
// info.keywords, info.creator, info.producer
```

Page count comes from the page tree's `/Count` (exact name token,
same dictionary, direct integer, overflow-checked) -- including
a page tree compressed in an object stream -- falling back
to counting page objects (raw and compressed) outside content
streams. Object streams are decoded strictly (`/N`/`/First`
header, FlateDecode, predictor); a malformed one contributes
nothing rather than a forged count, and a compressed catalog
or Info dictionary resolves for `/Root`/`/Info`. Metadata is
read from the trailer's `/Info` object by exact name token;
literal, hex, and indirect string values are decoded, including
UTF-16BE/LE with a byte-order mark and PDFDocEncoding otherwise.
The writer emits Info values as UTF-16BE, so metadata round-trips
exactly. Inputs over 64 MiB are rejected; `parse_file(path)`
checks the file size before reading.

`validate(bytes)` is a strict gate: header within the first
1024 bytes, `%%EOF` as the last non-whitespace content,
overflow-checked `startxref`, every classic xref subsection and
entry (including generation numbers) landing on its object
header, trailer `/Size` and a `/Root` that resolves to a catalog,
and no active-content actions (`/OpenAction`, `/AA`,
`/JavaScript`, `/JS`, `/Launch`) outside content streams.
Xref streams are fully decoded and checked: FlateDecode
(pure-Blood zlib/inflate with Adler-32 verification and output
caps) plus DecodeParms predictors (TIFF and PNG 10-15), `/W`
field widths, `/Index` subsections, and entry types 0/1/2 --
type-1 offsets must land on the matching object header and
type-2 entries must resolve into the claimed object stream at
the claimed index. The whole `/Prev` chain and hybrid
`/XRefStm` streams are validated (cycle/depth capped), a
malformed object stream rejects the file, and active content
hidden inside an object stream is caught. The parser does not
extract page text.

## Development

```bash
blood check
blood test    # 33 tests
cd examples && blood run     # writes sample.pdf (2 pages, shapes + JPEG) and parses it back
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with
the language.

## License

MIT.
