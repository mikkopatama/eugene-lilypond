# Eugene for LilyPond

Eugene is a music font modelled on French engraving from about 1890–1910, mainly the editions of E. Fromont. This package contains the version for [LilyPond](https://lilypond.org). The SMuFL version for Dorico, MuseScore and other notation software is in the main [Eugene repository](https://github.com/mikkopatama/eugenefont).

<img src="ClairdeLuneEugeneLilypond.png" />

**Status: beta.** Common notation is covered, but the font is not a complete replacement for Emmentaler, LilyPond's default. See [Coverage](#coverage).

[Clair de Lune.pdf](Clair%20de%20Lune.pdf) shows the first page of Debussy's piece, set with Eugene after the Fromont edition. Its text fonts, Roman Ionic and Nepomuk, are not included.

**Eugene for LilyPond is an official version of [Eugene](https://github.com/mikkopatama/eugenefont), published by the same author under the reserved font name.**

**EugeneText.otf** that you'll find from the original Eugene repository **[is not a serif style text font](http://smufl.formats.music/latest/specification/scoring-vs-text-applications.html)**. If you are looking for good text fonts for pairing with Eugene for Lilypond, consider checking out Nepomuk, Old Music Standard or Splentino. From commercial alternatives, Roman Ionic fits the style especially well.

## Requirements

LilyPond 2.26. Version 2.24 is not supported: time signature and tuplet numerals do not display correctly.

## Installation

Copy all nine files from `otf` into the `fonts/otf` folder of your LilyPond installation:

| System | Folder |
|---|---|
| Windows | `C:\Program Files\lilypond-2.26.0\share\lilypond\2.26.0\fonts\otf` |
| macOS, Linux | `<LilyPond folder>/share/lilypond/2.26.0/fonts/otf` |

The exact path depends on where LilyPond is installed and on its version number. To find the folder, look for the one that contains `emmentaler-20.otf`. After a LilyPond update, copy the files again.

The files do not need to be installed as system fonts.

## Usage

Add this to your score:

```lilypond
\version "2.26.0"

\paper {
  property-defaults.fonts.music = "eugene"
}
```

This changes the music symbols and the braces. Text fonts are set separately.

### Tuplet numerals

Eugene includes its own tuplet numerals. LilyPond sets tuplet numbers in the text font by default, so they have to be turned on:

```lilypond
\layout {
  \context {
    \Score
    \override TupletNumber.font-encoding = #'fetaText
    \override TupletNumber.font-features = #'("ss02")
    \override TupletNumber.font-size = #-1
  }
}
```

## Coverage

The font has 273 of the 663 glyphs in LilyPond 2.26's Emmentaler. LilyPond does not substitute missing symbols from Emmentaler. They are left out of the score, and the log does not warn about all of them, so check the output when using less common notation.

**Included:** common clefs, time signatures, noteheads, flags, rests, accidentals (including quarter tones), articulations, ornaments, fermatas, dynamics, pedal marks, fingering and figured bass numerals, Aiken and Sacred Harp noteheads, and braces.

**Not included:**

- Early music notation: mensural, Petrucci, Vaticana, Medicaea, Hufnagel and Kievan
- Accordion register symbols
- Funk and Walker shape noteheads
- X-shaped whole and half noteheads
- Tablature clef
- Stacked flags
- Arrowheads, and accidentals with arrows on both ends
- Snap pizzicato, half-open, organ pedal heel and toe, very short fermata, Haydn turn and alternative segno and coda signs
- Slashed and plus-sign figured bass numerals
- Lyric ties

## Reporting problems

Report problems in the [issue tracker](https://github.com/mikkopatama/eugene-lilypond/issues). Include the LilyPond version and a short example that shows the problem.

## License

Copyright © 2026 Mikko Patama. Eugene is released under the [SIL Open Font License 1.1](LICENSE.txt). It may be used, modified and shared freely, including in commercial scores, but not sold by itself. Modified versions may not use the name Eugene.

The X notehead comes from [Bravura](https://github.com/steinbergmedia/bravura), © Steinberg Media Technologies GmbH, under the same license.
