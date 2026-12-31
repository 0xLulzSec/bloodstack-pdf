# Example

`main.blood` in the package root is the runnable example. It builds
a two-page document — an A4 page with a header band, core-font text,
lines, rectangles, circles, and an embedded JPEG, then a US Letter
page with centered text and a row of bars — writes it to
`sample.pdf`, validates the structure, parses it back, and prints
the version, page count, and metadata.

Run it from the package root:

```bash
cd examples && blood run
```

Expected output:

```text
wrote sample.pdf (4069 bytes, valid)
version 1.4, 2 pages
title: Sample (pure Blood)
author: bloodstack-pdf example
subject: Text, shapes, and an embedded JPEG
```
