# Korean, Japanese and Chinese

Rules for screens in Korean, Japanese or Chinese. Read this before the passes when the screen is in one of these languages. Where a rule here differs from the passes in the skill, this one wins.

Most CJK slop is a Latin screen with the words swapped. The type rules were made for Latin, and a Latin font leaves the browser to pick a system fallback for every Hangul, Kana or Han glyph, so weights and widths change from line to line.

## Fonts

- Pick a family drawn for the script, with real weights. For example Pretendard, Noto Sans KR or IBM Plex Sans KR for Korean, Noto Sans JP or Zen Kaku Gothic New for Japanese, Noto Sans SC or Noto Sans TC for Chinese. A Latin family alone, like Inter or Geist, is not a choice for these screens.
- Set `lang` on the root, like `<html lang="ko">`, `ja`, `zh-Hans` or `zh-Hant`. Han characters are shared across the three languages, and the browser uses `lang` to pick glyph shapes and line breaking.
- Check that the web font actually loads. A screen that falls back to the system font is the most common reason a CJK page looks cheap.

## Type

- Headings at 600 to 700 are normal. CJK strokes are dense, so a 500 heading barely separates from 400 body text. Keep to three weights, like 400, 500 and 700. The 400 and 500 rule in the type pass is for Latin.
- No italic. CJK fonts have no real italic, so the browser slants the glyphs. Use weight or color.
- Body line height 1.5 to 1.7, a little looser than Latin, because the glyphs fill the whole em box.
- Letter spacing 0 for body and small text. Large headings can go to -0.01em or -0.02em.

## Line breaking

- Korean breaks between words. `word-break: keep-all` keeps a word from splitting across two lines, and `overflow-wrap: anywhere` still lets long links and numbers wrap.
- Japanese and Chinese break between characters. `line-break: strict` keeps small kana and closing punctuation from starting a line.
- Short headings get `text-wrap: balance`, so the last line is not a single syllable or character.

## Copy

- Sentence case does not apply. The same habit as uppercase tracked labels shows up as a small bold label above every heading. Keep one only where it says something the heading does not.
- A full sentence keeps its period even in a caption: a polite Korean sentence ending in 요 or 다, or a Japanese or Chinese sentence ending in 。. Labels, buttons and titles still have none.
- Japanese and Chinese use full-width punctuation. Japanese and Traditional Chinese quote with corner brackets (、。「」), Simplified Chinese with curly quotes (，。“”‘’). Korean uses Latin punctuation. Do not mix the two on one screen.

---

Part of unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.
