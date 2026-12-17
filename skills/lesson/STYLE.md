# Lesson style

One self-contained HTML file: inline CSS, inline SVG, no external scripts, fonts, or images. It must open offline and print cleanly.

## Page

- Single column, `max-width: 760px`, centered, `padding: 48px 20px 80px`.
- Body text 18px, line-height 1.6. Headings use the same family, weight 700, tight line-height (1.15).
- Font stack: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Code: `ui-monospace, "SF Mono", Consolas, monospace`.
- Paragraphs of at most 4 sentences. One idea per paragraph.

## Color

Define every color once as a CSS variable on `:root`. Light is the default; `--dark` sets `data-theme="dark"` on `<html>`.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#ffffff` | `#111413` | page |
| `--ink` | `#16191a` | `#eceeed` | text |
| `--muted` | `#5b6360` | `#a3aba7` | captions, labels |
| `--card` | `#f3f5f4` | `#1b1f1d` | boxes, callouts |
| `--line` | `#dfe4e1` | `#2c322f` | borders, diagram strokes |
| `--accent` | `#1e7340` | `#4cc27c` | the concept itself, links |
| `--warn` | `#b4441c` | `#f08a5d` | what breaks |
| `--ok` | `#1f6fb2` | `#6cb2f0` | the fix |

Rules:
- `--accent` marks only the concept the lesson teaches. Nothing else on the page uses it.
- `--warn` appears only in the "what breaks" and "why it breaks" rungs; `--ok` only in "how it is solved".
- Text contrast at least 4.5:1 on its background in both themes.

## Diagrams

- Inline `<svg>` with a `viewBox`, `width="100%"`, and a `<title>` for screen readers.
- 4–7 elements per diagram. Boxes: rounded rect (rx 8), fill `var(--card)`, stroke `var(--line)` 1.5px. Arrows: 1.5px `var(--muted)` with a small arrowhead marker.
- The highlighted element (the concept) gets stroke and label in `var(--accent)`, stroke 2.5px.
- Labels only: 1–3 words each, 14–16px, `fill: var(--ink)`. No sentences inside diagrams.
- Use `currentColor` or CSS variables inside the SVG so it follows the theme.
- A caption under each diagram, 15px, `var(--muted)`, one sentence.

## Structure

- Title (`h1`, 40px) and a one-sentence subtitle in `var(--muted)`.
- The **map** diagram right under the subtitle.
- Each ladder rung is a `<section>` with an `h2` (26px) and a small step label above it ("1 · Cena", "2 · O que quebra"…) in 13px uppercase `var(--muted)`, letter-spacing .06em.
- Concrete examples (names, values, steps) go in a `--card` box with an 8px radius and 16px padding. Step-by-step traces are an ordered list.
- The technical name, when it first appears (rung 4), is bold and in `var(--accent)`.

## Terms, Check, Sources

- **Terms:** a `<dl>`; `<dt>` bold, `<dd>` one line. "Avoid:" in `var(--muted)` italics.
- **Check:** each question is a `<details>` with the question in `<summary>` and the answer inside. Summary min-height 44px for touch.
- **Sources:** an ordered list of links; the next thing to read is marked "Próximo passo" (or the equivalent in the lesson's language) in an `--accent` pill.

## Motion and accessibility

- No animation except `details` open/close; respect `prefers-reduced-motion`.
- Visible focus: `outline: 3px solid var(--accent); outline-offset: 2px`.
- `lang` attribute set to the lesson's language.
- `@media print`: white background, black text, no shadows, keep diagrams.
