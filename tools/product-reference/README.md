# DevLab I2C D-Pad Module product reference source

MPN: **UE0173**

The chapters in `chapters/` are assembled in the order specified by `book.yml`. They use the product-specific resources under `hardware/`.

Run from the repository root:

```bash
./tools/product-reference/build.sh
```

The script writes Markdown, DOCX, HTML, and PDF files named `unit_product_reference_v_1_1_0_ue0173_devlab_i2c_d_pad_module.*` under `build/product-reference/` by default. Pass a directory path as the first argument to change the output location.

A product-specific schematic was not present in the selected source package.

The generated Markdown uses the accompanying `assets/` directory.

## Figure sizes

Use these widths in chapter image attributes: board views up to 4.25 in, technical drawings 6.2 in, pinouts 5.4 in, block and protocol diagrams 6 in, connection guides 5.8 in, and software screenshots 2.6 in. Limit portrait board views to about 2.6 in high and preserve the original aspect ratio.

## Chapter pagination

Let subsections flow across pages. Reserve explicit page breaks for chapters or full-page figures that need a separate layout.
