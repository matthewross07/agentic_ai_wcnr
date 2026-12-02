# Agentic-AI for WCNR

Slides for a talk to the unit heads of the Warner College of Natural Resources at Colorado State University, December 2, 2026. The talk goes from what agentic AI makes possible in general to what CSU policy allows and what the college can do next.

Open `index.html` in a browser to view the deck. Arrow keys move between slides, and Space plays or pauses the film.

## Disclosure

- **Author.** Matt Ross. This is not an official publication of Colorado State University.
- **Use of AI.** I built this deck with Anthropic's Claude (Fable 5.2, in Claude Code). It researched CSU's policy pages, gathered quotes and links, and wrote the slides and the code behind them from my outline. I directed the work and own what is here.
- **What was checked.** The claims about CSU's data levels and approved tools were read from public CSU and CSU System pages on December 2, 2026 and spot-checked against the live pages the same day. Each slide links its sources. The pages change, so follow the links before relying on a slide.
- **Quotes.** The Terence Tao line is quoted from Quanta Magazine. The Strogatz and Sanderson lines are paraphrases, linked to their sources.

## Files

| File | What it is |
|---|---|
| `index.qmd` | The slides (Quarto reveal.js) |
| `deck.scss` | Look and layout |
| `tracker.html` | The section tracker bar and small slide behaviors |
| `index.html`, `index_files/` | The rendered deck |
| `assets/` | The data symphony film and its poster frame |

## Rebuild

```bash
quarto render index.qmd
```
