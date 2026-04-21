# Visual Language

Use this reference when you want to reuse the imported skill's editorial presentation style or adapt it to a new publication theme.

## Important Constraint

The imported skill assumes a cinematic dark theme. Keep the structure and hierarchy, but only keep the exact palette if it matches the publication.

## Reusable Token Model

Keep a token set like this even if the colors change:

```css
:root {
  --bg: #080c14;
  --surface: #0f1623;
  --border: #1e2a3a;
  --text: #e8edf4;
  --muted: #7a8fa6;
  --accent: #f97316;
  --accent-2: #3b9eff;
  --accent-3: #22d3a0;
  --danger: #f43f5e;
  --highlight: #fbbf24;
}
```

Even in a lighter theme, keep the same semantic split:

- page background
- raised surface
- borders
- body text
- muted labels
- one dominant accent
- supporting series colors

## Accent Strategy

The source skill uses orange as the hero accent. The underlying rule is stronger than the specific color:

- Pick one dominant accent for active steps, key data highlights, labels, and links.
- Reserve secondary colors for multi-series charts or status states.
- Keep annotation colors distinct from regular series colors.

## Typography

The imported skill's typography logic is sound:

- Use an expressive display face for major headlines
- Use a more neutral UI or body face for narrative text and labels
- Keep labels small, uppercase, and high-contrast
- Let the hero headline scale fluidly with `clamp()`

The exact font families can change. The hierarchy should not.

## Spacing And Rhythm

Useful starting values from the source skill:

- Content max width: `1200px`
- Horizontal section padding: `24px`
- Step card padding: `28px`
- Desktop chart height: about `480px`
- Mobile chart height: about `300px`
- Step min-height: about `80vh`

Adjust these to the publication, but keep enough vertical rhythm for each narrative beat to land.

## Surface Treatment

The imported card treatment is effective for active-step storytelling:

- Slightly raised surface
- Subtle border
- Stronger accent border on the active edge
- Lower opacity for inactive steps
- Small translation or shadow change for the active state

This works in both dark and light themes as long as contrast remains strong.
