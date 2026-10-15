# SpellBookOS marketing assets

## Art

- `grimalkin.svg` — transparent 640 × 430 ink-dot familiar; warm charcoal, muted ink and oxblood. Best on Soft Paper. Fixed art; no machine identifiers or machine-specific markings.
- `grimalkin-chalk.svg` — transparent chalk variant for a dark editorial section. Pale oxblood is decorative, not a text color.
- `seal.svg` — transparent 100 × 100 concentric circle, square, diamond and crossing rune, with an oxblood center.
- `sigils.svg` — transparent 392 × 88 strip: ○ □ ◇ △. Geometric paths rather than font-dependent glyphs.

All SVGs have native titles/descriptions, contain only paths/circles and descriptive metadata, and contain no scripts, embedded raster images, external links, application code or private diagnostics. XML parsing passed for each asset. Do not use the SVG's internal title as the only accessible label for a linked logo; give the containing link an accessible name.

## Paper direction

Soft Paper: background #eee4cf, alternate #d7c8aa, ink #292521, muted #5c5247, oxblood #7a3029. Black Paper uses a black frame around pale #f4f3ef paper with #080808 ink. White Paper uses a white frame around #101010 paper with #f8f8f5 chalk. These names describe the binding, so do not rename the light/dark treatments from assumption. Use a literary serif for display and a restrained monospace for annotations. Avoid made-up testimonials, download figures and tested-hardware claims.

## Suggested public copy

Eyebrow: A personal operating system, in ink.
Headline: A machine you can read.
Intro: SpellBookOS brings a book, a familiar and a small vocabulary of spells to the desktop. Read what is true. See what an action means. Decide what happens next.

Philosophy: Quiet, with a reason. The book can grow quieter as familiar actions become fluent. Its explanations remain within reach.

The book: One page for the machine as it is. Another for the actions you can take.
The familiar: Meet Grimalkin — a watchful cat in ink dots, present at the edge of the desktop.
Words and marks: Type a verb. Draw a sigil. Keep a small vocabulary close at hand.
The papers: Carbon, chalk or warm stock. Three papers share one visual language.

Status: An early preview. The installer design can be explored; a verified bootable ISO and real installation are still in development.
CTA while ISO is unavailable: Follow the next chapter.
ISO label while unavailable: ISO — in preparation.
Do not link to the previous source release from a public download button once the source repositories are private. Do not promise rollback, production readiness, microphone isolation, successful VM installation or ISO availability from these notes.

## Provenance

The Grimalkin silhouette is adapted directly from `desktop/share/grimoire/ascii/grimalkin-idle.txt` in the local Grimoire repository, using the desktop's documented dot representation. Color values come from `desktop/share/grimoire/themes/{soft-paper,black-paper,white-paper}/theme.toml`. No wallpaper or external imagery is included. The seal is a fresh geometric drawing of the established circle/square/diamond/rune identity. The strip is a fresh drawing of the four elementary sigils named in `docs/BOOK.md`. Copy is original, grounded in that document's account of the book, quiet mode, familiar and gestures. The document's old statement about future bootable lives is deliberately not repeated as a release promise.

The installer QML and generated installer art were reference-only; no installer source or GPL code was copied into these artwork files. Existing desktop art is covered by the repository's MIT license, reproduced below. Retain this notice with public distributions of the adapted art.

## Source license notice

MIT License

Copyright (c) 2026 SpellBookOS contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
