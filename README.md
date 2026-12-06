# Thoth

**Thoth** is an open-source Egyptian hieroglyph font from the [Bastet](https://github.com/bastet00) project that stacks and groups signs into quadrats. 
You can test directly in this [web keyboard](https://bastet-app.com/keyboard) 

![Five words, ḥtp, nfr, ꜥnḫ, snb and rn: in other fonts each is a row of signs; in Thoth each is one stacked group](documentation/image1.png)
Thoth now also supports new Unicode features like damage and mirror
<p align="center">
  <img width="875" height="1024" alt="image" src="https://github.com/user-attachments/assets/304e7803-be8e-43c3-89a4-90adf489c75a" />
</p>

It is named after Thoth (Egyptian *ḏḥwtj*, Djehuty; Arabic تحوت), the god who in Egyptian belief gave people the hieroglyphic script.

Status: **work in progress** – the font builds and contains the signs, imported from Noto Sans Egyptian Hieroglyphs, and the Latin letters for Egyptological transliteration (ꜣ ꜥ ḥ ḫ ẖ š ṯ ḏ and the rest), taken from Noto Sans (see [Credits](#credits)). It draws groups with Unicode's Egyptian hieroglyph format controls: the joiners, insertions, overlay, one level of nested groups, enclosures such as the cartouche, mirrored signs and damage shading (see the table below). Common groups also stack in plain text without any control (see below). Right-to-left runs are not supported yet.

## What the font does

Unicode encodes hieroglyph layout with format controls (U+13430–U+13455). The font contains the OpenType rules that turn them into a quadrat:

| Control | Code point | Meaning |
|---|---|---|
| Vertical joiner | U+13430 | next sign goes under this one |
| Horizontal joiner | U+13431 | signs side by side inside a group |
| Insert at corners | U+13432–U+13435 | small sign tucked into a corner |
| Overlay middle | U+13436 | two signs drawn across each other |
| Begin / end segment | U+13437 / U+13438 | a group inside a group (one level) |
| Insert at middle, top, bottom | U+13439–U+1343B | small sign placed inside or centred on a sign |
| Begin / end enclosure | U+1343C–U+1343F | a cartouche, ḥwt or wall drawn around any number of groups |
| Mirror horizontally | U+13440 | the sign before it faces the other way |
| Damage modifiers | U+13447–U+13455 | shading over the damaged quarters of the sign before it |

Input the font cannot draw (a control in the wrong place, nesting deeper than one level, a mirrored sign in the smallest group sizes) shows its signs with a dashed box, never hidden text.

Example: `𓂋` U+13430 `𓈖` renders as 𓂋 above 𓈖 in one group.

### Automatic stacking

Almost no text contains these controls, so Thoth also stacks the words of its own word list when they are typed as plain signs: `𓂋𓈖` comes out as 𓂋 above 𓈖 without anything typed between them. The list (`scripts/stack/automatic.txt`, 90 words; see its header) is the project's own: the words of the Bastet course (units 1 and 2), the project's test words, and the owner's bird-corner words, each in its standard spelling. For a word in the list the font adds the same controls a writer would type, so the result looks exactly as with the controls. Words of the list typed together without spaces (`𓄤𓆑𓂋𓋹𓈖𓐍`, nfr ꜥnḫ) are read as separate words, as if spaces stood between them, when every sign of the run belongs to one of them. Outside the list one rule goes by two hand-edited sign lists, the owner's decisions, read from left to right: a sign stacks with what comes first. Two half-block signs in a row (`scripts/stack/half_block.txt`, 154 low, wide signs such as 𓊃, 𓆑, the bread 𓏏 and the two strokes 𓏭: `𓏏𓈖` comes out as 𓏏 above 𓈖) stack one above the other; so do a half-block sign and a partner sign (`scripts/stack/partners.txt`, 24 signs such as the pot 𓏌 and the placenta 𓐍) in either order, the first above, when the two are at most a quadrat high together (`𓈖𓏌𓈖`, n, the pot, n, comes out as 𓈖 above 𓏌, then 𓈖; `scripts/stack/layout.py`, rules A7 to A9). The half-block list was first derived from the shape of the signs (at most half the quadrat high and at least 13 of its 28 half units wide), then adjusted by the owner: the jar stand 𓎼, the stool 𓊪 and the single stroke 𓏤 are in it, narrower as they are, and the number signs are not, as numbers stand side by side (`𓍫𓎏`, 500 20, stays a row). Everything else keeps its signs in a row rather than risk a wrong stack: type the controls to stack it.

- Explicit controls always win: a sign right after a control starts no automatic block, and an automatic block never reaches a control; a word of the list wins over the shape rule.
- To keep two signs apart, put a space or ZWNJ (U+200C) between them.
- To switch the automatic layer off, turn off the OpenType feature `calt` (CSS `font-feature-settings: "calt" 0`; HarfBuzz `-calt`). The controls keep working.

## Where it will be used

- **bastet-app** (Flutter, Android + iOS): bundled in `assets/fonts/`, so every user gets it with an app update. Flutter shapes text itself, so it does not depend on fonts installed on the phone.
- **bastet-website**: loaded with `@font-face`, so every visitor gets it.
- **simple-keyboard-hiero** (Android): can show stacked groups on the keys. Text typed into other apps still uses that app's own font.

## Building

This repository follows the [Google Fonts project template](https://github.com/googlefonts/googlefonts-project-template), so it can later be submitted to Google Fonts.

```bash
make build   # builds into fonts/ (runs sources/build.sh inside the virtual environment)
make test    # runs the shaping test, then fontspector with the Google Fonts profile
make proof   # HTML proofs in out/proof
```

The only hand-edited font source is `sources/Thoth-Regular.ufo`. `sources/build.sh` is the one build command, in two steps:

1. The generator in `scripts/stack` reads the source and writes the font that gets compiled to `sources/build/` (not committed): `layout.py` decides where every sign of a group goes, `glyphs.py` adds a scaled copy of each sign per size level and the empty marker glyphs, and `features.py` writes the OpenType rules (GSUB `calt` for the automatic layer and `rlig`, GPOS `mark`/`mkmk`) that compute the same layout while the text is shaped.
2. `gftools builder` compiles it as set up in `sources/config.yaml`, and adds the Latin letters from a tagged Noto Sans release, which it downloads on the first build.

`tests/test_layout.py` checks the layout rules; `tests/test_shaping.py` shapes text with HarfBuzz and checks that the font draws every group exactly as `layout.py` says. The font is a static TTF and stays unhinted (the size levels are scaled components). Built fonts are not committed; GitHub Actions builds them, and tagged releases (e.g. `0.100`) get a zip attached.

## Road to Google Fonts

1. Write the quadrat rules (flat groups done).
2. Get `make build` and `make test` passing in CI.
3. Make the repository public and tag a release.
4. Open an "Add font" issue at [google/fonts](https://github.com/google/fonts/issues).

## Credits

The sign outlines come from [Noto Sans Egyptian Hieroglyphs](https://github.com/notofonts/egyptian-hieroglyphs), designed by the Monotype Design Team for the Noto project and published under the SIL Open Font License (imported at commit `209775d`). The Latin letters, combining marks and brackets for transliteration come from [Noto Sans](https://github.com/notofonts/latin-greek-cyrillic) (release `NotoSans-v2.015`), also under the SIL Open Font License. Both copyright notices are kept in `OFL.txt` and in the font.

## License

[SIL Open Font License 1.1](OFL.txt). 
