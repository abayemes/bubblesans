# Bubble Sans

![Bubble Sans specimen](documentation/specimen.png)

Bubble Sans is a neutral handwritten typeface designed for comic book lettering. Inspired by the speech bubble lettering of early-2000s comics, its elastic strokes and subtle asymmetry convey the liveliness of handwriting while keeping the neatness of digital lettering. With wide proportions and open shapes, Bubble Sans stays highly legible even in dense speech bubbles. Thanks to its neutrality and precision it does not overwhelm the reader and is easy on the eyes. This is especially important in children's publications: the even letterforms help beginning readers recognize text more quickly and follow the story with interest.

The design is unicase (all caps): lowercase letters share the shapes of the capitals (except "i"), which suits comic lettering.

The typeface includes alternative Cyrillic and Latin letterforms as well as additional decorative symbols. It supports Latin, Cyrillic, Greek, Armenian, Georgian and Old Turkic scripts, opening up broad possibilities for lettering and display typography in multilingual projects.

Bubble Sans performs equally well in speech bubbles, headlines, children's books and posters.

## Scripts

Latin, Cyrillic (including Kazakh letters), Greek, Armenian, Georgian, Old Turkic.

## Design

Designed by Abay Emes (QR Type) — https://instagram.com/qrtype/

## License

Bubble Sans is licensed under the SIL Open Font License, Version 1.1. See [OFL.txt](OFL.txt). It can be freely used in print and digital projects.

## Building

The TTF in `fonts/ttf/` is exported from the FontLab source (`sources/BubbleSans-Regular.vfc`); `sources/BubbleSans-Regular.ufo` is an open-format export of the same design. To build from the UFO:

```
python3 -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
pip install -r requirements.txt
gftools builder sources/config.yaml
```

Run `fontbakery check-googlefonts fonts/ttf/BubbleSans-Regular.ttf` to check the result.

## Repository layout

- `sources/` — font source files (FontLab `.vfc`, UFO) and `config.yaml`
- `fonts/ttf/` — compiled TrueType fonts
- `documentation/` — specimen image
- `OFL.txt` — license
- `CHANGELOG.txt` — version history
