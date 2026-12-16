# Design system discovery checklist

Maintainer reference for `extract-design-guidelines`. Agents should use the checklist embedded in `SKILL.md`; this file is optional deep reference and is not loaded by default.

## Search commands (examples)

```bash
# Tailwind / PostCSS
rg -l "tailwind" --glob '*.{js,ts,cjs,mjs}'
rg "theme\\s*:" tailwind.config.*

# CSS variables
rg "--[a-z]" --glob '*.css' --glob '*.scss'

# Token modules
rg -l "tokens|createTheme|ThemeProvider" --glob '*.{ts,tsx,js,jsx}'

# shadcn
test -f components.json && cat components.json

# Storybook
test -d .storybook && ls .storybook

# React Native theme
rg -l "StyleSheet|useTheme|NativeWind" apps/mobile packages/
```

## Output quality bar

- Minimum: updated `theme-and-tokens.md` with at least color + typography evidence, or explicit “not found in repo” per category
- `index.md` must list which apps were scanned
- Gaps section required when scaffold placeholders remain unchanged