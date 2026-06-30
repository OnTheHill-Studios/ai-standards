# OTH Brand Standards

These standards apply to all OTH projects regardless of platform, tool, or output format. Any agent producing visual output — UI, editor tooling, documentation, web, or otherwise — must follow these rules.

---

## Color Palette

**Never introduce arbitrary color values.** All colors used in any OTH project must come from the official brand palette.

The palette is maintained in the public [brand-assets repository](https://github.com/OnTheHill-Studios/brand-assets) and is available in two formats:

| Format | URL | When to use |
|--------|-----|-------------|
| JSON (hex, tool-agnostic) | `https://raw.githubusercontent.com/OnTheHill-Studios/brand-assets/master/Color%20Pallette/palette.json` | Preferred — use for any tool or context that accepts hex color values |
| Unity `.colors` | `https://raw.githubusercontent.com/OnTheHill-Studios/brand-assets/master/Color%20Pallette/OnTheHill%20Color%20Pallette.colors` | Unity Editor color picker only (linear 0–1 float format) |

Before writing any code or authoring any file that includes color values, fetch `palette.json` and use the `hex` values from it. The current palette for quick reference — but always verify against the live file, as it is the single source of truth:

| Swatch | Hex | Role |
|--------|-----|------|
| Gold | `#BAA565` | Primary accent |
| Sage | `#7C8E7A` | Secondary accent |
| Green | `#649957` | Success |
| Off-white | `#F5F2EC` | Background / elevated surface |
| Light Gray | `#E9E9E9` | Surface |
| Neutral Greige | `#B8AF9F` | Border / divider / disabled |
| Near Black | `#232323` | Text / dark surface |
| Dark Brown | `#513C2C` | Warm neutral |
| Crimson | `#AD352F` | Error / danger |
| Amber | `#D4891F` | Warning |
| Slate Blue | `#465572` | Info / cool neutral |
