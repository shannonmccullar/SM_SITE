# Brand Guide — Shannon McCullar

Color, type, and voice for a calm, literary site — maritime in spirit, never nautical in décor.

## Color

Ink and Paper carry nearly everything. Harbor Grey does the daily work of links and labels. Ballast Maroon marks a topic, rarely. Champagne Gold is reserved for the one moment per page that should feel lit — an underline, a single word.

| Name | Hex | Token | Usage |
|---|---|---|---|
| Fogged Paper | `#ECE9E4` | `--color-paper` | Background, always |
| Deep Sounding Blue | `#1F2F36` | `--color-ink` | Body text, headings |
| Harbor Grey | `#4C5A66` | `--color-harbor` | Links, labels, section marks |
| Ballast Maroon | `#6E4340` | `--color-maroon` | Topic tags, rare emphasis |
| Champagne Gold | `#C9A66B` | `--color-gold` | One underline, one word — no more |

Supporting neutrals aren't new tokens: rules use Ink at 15% opacity; secondary text uses Ink at 55–65% opacity.

## Typography

Instrument Serif carries headings in roman by default. Its italic cut — genuinely lighter strokes, not a faked weight — is reserved for a single word or line per page, never a running style. Work Sans handles everything else: body copy, labels, links, meta.

- **Instrument Serif** — Google Fonts, weight 400 + italic
- **Work Sans** — Google Fonts, weights 400 / 500 / 700

### Scale

| Role | Size / line-height | Weight / family |
|---|---|---|
| Eyebrow label | 11px, tracked .16em, uppercase | Work Sans 700 |
| H1 | 56px / 1.1 | Instrument Serif 400 |
| H2 | 32px / 1.2 | Instrument Serif 400 |
| H3 | 22px / 1.3 | Instrument Serif 400 |
| Body | 17px / 1.7 | Work Sans 400 |
| Link | 15px, gold underline (2px, `--color-gold`) | Work Sans 700, color `--color-harbor` |
| Meta / small | 13px | Work Sans 500, Ink @ 55% opacity |

## Voice

**Calm, not quiet.**

**Do:** generous whitespace and a narrow reading column; thin rules instead of boxes or shadows; one bright accent per page, used once; restraint in italics — a word, not a paragraph.

**Don't:** nautical props or iconography; heavy card shadows or boxed containers; decorative motion without purpose; more than one loud color at a time; old-fashioned or typewriter-style headline type.

## Tokens for code

```css
:root {
  --color-paper:  #ECE9E4;
  --color-ink:    #1F2F36;
  --color-harbor: #4C5A66;
  --color-maroon: #6E4340;
  --color-gold:   #C9A66B;

  --font-heading: 'Instrument Serif', Georgia, 'Times New Roman', serif;
  --font-body: 'Work Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

For email and slide decks, where these two fonts often won't load: fall back to Georgia italic for headings (a reasonable stand-in for Instrument Serif's character) and system-ui for body.
