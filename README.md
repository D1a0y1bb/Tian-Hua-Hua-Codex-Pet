<div align="center">

# Tian Hua Hua Codex Pet

Codex-compatible digital pet package for `田花花`.

![Contact sheet](tian-hua-hua-run/qa/contact-sheet.png)

</div>

## Overview

`田花花` is a round pixel-style calico cat companion made for the Codex pet feature. The package contains the final pet metadata, transparent animated spritesheet, source generation files, QA contact sheet, validation report, and preview videos.

## Package

Use the files in `pet-package/` as the installable pet package:

```text
pet-package/
  pet.json
  spritesheet.webp
```

The spritesheet is `1536 x 1872`, arranged as an 8 x 9 atlas with `192 x 208` cells.

## Contents

- `pet-package/`: final Codex pet package.
- `tian-hua-hua-run/final/`: final spritesheet and validation output.
- `tian-hua-hua-run/qa/`: contact sheet, review report, run summary, and preview videos.
- `tian-hua-hua-run/prompts/`: generation prompts for the base pet and animation rows.
- `tian-hua-hua-run/references/`: canonical reference and layout guides.

## Validation

The included validation report marks the spritesheet as OK:

```text
tian-hua-hua-run/final/validation.json
```

## License

MIT

