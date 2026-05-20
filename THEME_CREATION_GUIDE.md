# Theme Creation Guide

This guide walks through creating custom themes for Terax. Themes control the visual appearance of the terminal, code editor, and UI elements.

## What Can Be Themed?

Terax supports theming for:

1. **Terminal colors** — 16 ANSI colors + background/foreground/cursor
2. **Editor themes** — Syntax highlighting via CodeMirror 6
3. **UI accents** — (Future) Primary color, borders, highlights

Currently, Terax ships with these built-in themes:

**Terminal**: (inherited from xterm.js defaults + custom overrides)

**Editor**: Tokyo Night, Nord, GitHub, Atom One, Aura, Copilot, Xcode

This guide focuses on **editor themes** since they're the most actively themed surface. Terminal color schemes and UI accents will be expanded in future releases.

## Editor Theme Architecture

Terax uses **CodeMirror 6** for the code editor. Themes are defined in `src/modules/editor/lib/themes.ts`.

### Theme Structure

A CodeMirror 6 theme is a JavaScript object with:
- **Base settings** — editor background, foreground, selection, cursor
- **Syntax highlighting** — token-level colors via `HighlightStyle`
- **UI elements** — gutter, line numbers, active line, search matches

Example structure:
```typescript
import { EditorView } from "@codemirror/view";
import { HighlightStyle, syntaxHighlighting } from "@codemirror/language";
import { tags as t } from "@lezer/highlight";

export const myTheme = EditorView.theme({
  // Base styles
  "&": {
    backgroundColor: "#1e1e1e",
    color: "#d4d4d4",
  },
  ".cm-content": {
    caretColor: "#d4d4d4",
  },
  ".cm-cursor, .cm-dropCursor": {
    borderLeftColor: "#d4d4d4",
  },
  "&.cm-focused .cm-selectionBackground, .cm-selectionBackground": {
    backgroundColor: "#264f78",
  },
  ".cm-activeLine": {
    backgroundColor: "#282828",
  },
  ".cm-gutters": {
    backgroundColor: "#1e1e1e",
    color: "#858585",
    border: "none",
  },
  ".cm-activeLineGutter": {
    backgroundColor: "#282828",
  },
});

export const myThemeHighlightStyle = HighlightStyle.define([
  { tag: t.keyword, color: "#569cd6" },
  { tag: [t.name, t.deleted, t.character, t.macroName], color: "#9cdcfe" },
  { tag: [t.propertyName], color: "#9cdcfe" },
  { tag: [t.variableName], color: "#9cdcfe" },
  { tag: [t.function(t.variableName)], color: "#dcdcaa" },
  { tag: [t.labelName], color: "#c586c0" },
  { tag: [t.color, t.constant(t.name), t.standard(t.name)], color: "#4ec9b0" },
  { tag: [t.definition(t.name), t.separator], color: "#d4d4d4" },
  { tag: [t.className], color: "#4ec9b0" },
  { tag: [t.number, t.changed, t.annotation, t.modifier, t.self, t.namespace], color: "#b5cea8" },
  { tag: [t.typeName, t.typeOperator], color: "#4ec9b0" },
  { tag: [t.operator, t.operatorKeyword], color: "#d4d4d4" },
  { tag: [t.url, t.escape, t.regexp, t.link], color: "#ce9178" },
  { tag: [t.meta, t.comment], color: "#6a9955" },
  { tag: t.strong, fontWeight: "bold" },
  { tag: t.emphasis, fontStyle: "italic" },
  { tag: t.link, textDecoration: "underline" },
  { tag: t.heading, fontWeight: "bold", color: "#569cd6" },
  { tag: [t.atom, t.bool, t.special(t.variableName)], color: "#569cd6" },
  { tag: t.invalid, color: "#f44747" },
  { tag: t.strikethrough, textDecoration: "line-through" },
]);

export const myThemeExtension = [
  myTheme,
  syntaxHighlighting(myThemeHighlightStyle),
];
```

## Step-by-Step: Creating a New Theme

### 1. Choose a Name and Color Palette

Pick a distinctive name (e.g., "Dracula", "Solarized Dark", "Monokai Pro").

Define your color palette:
```typescript
const palette = {
  background: "#282a36",
  foreground: "#f8f8f2",
  comment: "#6272a4",
  cyan: "#8be9fd",
  green: "#50fa7b",
  orange: "#ffb86c",
  pink: "#ff79c6",
  purple: "#bd93f9",
  red: "#ff5555",
  yellow: "#f1fa8c",
};
```

### 2. Create the Base Theme

Open `src/modules/editor/lib/themes.ts` and add your theme:

```typescript
export const draculaTheme = EditorView.theme({
  "&": {
    backgroundColor: palette.background,
    color: palette.foreground,
  },
  ".cm-content": {
    caretColor: palette.foreground,
  },
  ".cm-cursor, .cm-dropCursor": {
    borderLeftColor: palette.foreground,
  },
  "&.cm-focused .cm-selectionBackground, .cm-selectionBackground": {
    backgroundColor: "#44475a", // Dracula selection
  },
  ".cm-activeLine": {
    backgroundColor: "#44475a",
  },
  ".cm-gutters": {
    backgroundColor: palette.background,
    color: "#6272a4", // Dracula comment
    border: "none",
  },
  ".cm-activeLineGutter": {
    backgroundColor: "#44475a",
  },
  ".cm-lineNumbers .cm-gutterElement": {
    minWidth: "40px",
    textAlign: "right",
    paddingRight: "8px",
  },
});
```

### 3. Define Syntax Highlighting

Map Lezer tags to your colors:

```typescript
export const draculaHighlightStyle = HighlightStyle.define([
  // Keywords: if, for, const, function, return
  { tag: t.keyword, color: palette.pink },
  
  // Variable names
  { tag: [t.name, t.variableName], color: palette.foreground },
  
  // Function names
  { tag: [t.function(t.variableName)], color: palette.green },
  
  // Class names
  { tag: [t.className, t.typeName], color: palette.cyan },
  
  // Strings
  { tag: [t.string], color: palette.yellow },
  
  // Numbers
  { tag: [t.number], color: palette.purple },
  
  // Comments
  { tag: [t.comment, t.lineComment, t.blockComment], color: palette.comment },
  
  // Operators: +, -, *, /, =
  { tag: [t.operator, t.operatorKeyword], color: palette.pink },
  
  // Properties: object.property
  { tag: [t.propertyName], color: palette.foreground },
  
  // Booleans and null
  { tag: [t.bool, t.null], color: palette.purple },
  
  // RegEx and escape sequences
  { tag: [t.regexp, t.escape], color: palette.red },
  
  // Markdown bold
  { tag: t.strong, fontWeight: "bold" },
  
  // Markdown italic
  { tag: t.emphasis, fontStyle: "italic" },
  
  // Markdown links
  { tag: t.link, color: palette.cyan, textDecoration: "underline" },
  
  // Markdown headings
  { tag: t.heading, fontWeight: "bold", color: palette.pink },
  
  // Invalid syntax
  { tag: t.invalid, color: palette.red },
]);
```

### 4. Export the Complete Theme

Combine the base theme and syntax highlighting:

```typescript
export const draculaThemeExtension = [
  draculaTheme,
  syntaxHighlighting(draculaHighlightStyle),
];
```

### 5. Register in Theme List

Add your theme to the available themes in `src/modules/editor/lib/themes.ts`:

```typescript
export const editorThemes = {
  "tokyo-night": tokyoNightThemeExtension,
  nord: nordThemeExtension,
  github: githubThemeExtension,
  "atom-one": atomOneThemeExtension,
  aura: auraThemeExtension,
  copilot: copilotThemeExtension,
  xcode: xcodeThemeExtension,
  dracula: draculaThemeExtension, // <-- Add here
};
```

### 6. Add to Settings UI

Update the settings dropdown to include your theme:

In `src/settings/EditorSettings.tsx` (or wherever theme selection lives):

```typescript
const themeOptions = [
  { value: "tokyo-night", label: "Tokyo Night" },
  { value: "nord", label: "Nord" },
  { value: "github", label: "GitHub" },
  { value: "atom-one", label: "Atom One" },
  { value: "aura", label: "Aura" },
  { value: "copilot", label: "Copilot" },
  { value: "xcode", label: "Xcode" },
  { value: "dracula", label: "Dracula" }, // <-- Add here
];
```

### 7. Test Your Theme

```bash
# Run dev server
pnpm tauri dev

# In Terax:
# 1. Open Settings
# 2. Go to Editor tab
# 3. Select your theme
# 4. Open a code file to see it in action
```

Test with multiple file types:
- **JavaScript/TypeScript** — functions, classes, strings, comments
- **Python** — indentation, decorators, f-strings
- **Rust** — lifetimes, macros, attributes
- **Markdown** — headers, bold, italic, links
- **JSON** — keys, values, nesting

## Color Palette Guidelines

### Contrast

Ensure sufficient contrast between:
- Background and foreground (4.5:1 minimum for WCAG AA)
- Syntax colors and background (3:1 minimum)

Test with online tools:
- https://webaim.org/resources/contrastchecker/
- https://contrast-ratio.com/

### Token Color Mapping

Follow conventional expectations:

| Token Type | Common Colors | Examples |
|------------|---------------|----------|
| Keywords | Purple, Pink, Blue | `if`, `for`, `function`, `const` |
| Strings | Yellow, Green, Orange | `"hello"`, `'world'` |
| Numbers | Purple, Cyan | `42`, `3.14` |
| Comments | Gray, Muted | `// comment`, `/* block */` |
| Functions | Green, Yellow | `myFunction()` |
| Classes | Cyan, Green | `MyClass`, `React.Component` |
| Operators | Pink, White | `+`, `-`, `=`, `&&` |
| Booleans | Purple, Blue | `true`, `false`, `null` |
| RegEx | Red, Orange | `/pattern/g` |

### Dark vs Light Themes

**Dark themes:**
- Background: #1e1e1e to #2b2b2b
- Foreground: #d4d4d4 to #ffffff
- Avoid pure black (#000000) — causes eye strain
- Use slightly muted colors for syntax

**Light themes:**
- Background: #ffffff to #fafafa
- Foreground: #333333 to #1e1e1e
- Avoid pure white (#ffffff) backgrounds with bright syntax colors
- Use darker, saturated colors for syntax

## Testing Across File Types

Your theme should look good in all supported languages:

### JavaScript/TypeScript
```typescript
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### Python
```python
def factorial(n: int) -> int:
    """Calculate factorial recursively."""
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

### Rust
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    let sum: i32 = numbers.iter().sum();
    println!("Sum: {}", sum);
}
```

### Markdown
```markdown
# Heading 1
## Heading 2

**Bold text** and *italic text*

- List item 1
- List item 2

[Link](https://example.com)
```

### JSON
```json
{
  "name": "terax-ai",
  "version": "1.0.0",
  "dependencies": {
    "react": "^19.0.0"
  }
}
```

## Advanced: Terminal Color Schemes (Future)

Terminal color schemes will follow this structure (not yet implemented):

```typescript
interface TerminalTheme {
  name: string;
  colors: {
    background: string;
    foreground: string;
    cursor: string;
    cursorAccent: string;
    selection: string;
    black: string;
    red: string;
    green: string;
    yellow: string;
    blue: string;
    magenta: string;
    cyan: string;
    white: string;
    brightBlack: string;
    brightRed: string;
    brightGreen: string;
    brightYellow: string;
    brightBlue: string;
    brightMagenta: string;
    brightCyan: string;
    brightWhite: string;
  };
}
```

Once terminal theming is implemented, themes should coordinate:
- **Editor background** ≈ **Terminal background**
- **Editor foreground** ≈ **Terminal foreground**
- Consistent color palette across surfaces

## Contributing Your Theme

### PR Checklist

When submitting a theme PR:

- [ ] Theme works in light and dark modes (or specify which it's designed for)
- [ ] Tested with JavaScript, Python, Rust, Markdown, JSON
- [ ] Sufficient contrast (checked with online tools)
- [ ] Added to `editorThemes` export
- [ ] Added to settings UI dropdown
- [ ] Screenshot included in PR description
- [ ] Theme name is unique (not conflicting with existing themes)
- [ ] No external dependencies (self-contained in `themes.ts`)

### PR Template

```markdown
## Summary
Adds [Theme Name] color scheme for the code editor.

## Screenshot
[Include screenshot showing the theme in action with different file types]

## Color Palette
- Background: #xxxxxx
- Foreground: #xxxxxx
- Keywords: #xxxxxx
- Strings: #xxxxxx
- Comments: #xxxxxx
- Functions: #xxxxxx

## Inspiration
[Optional: mention if theme is based on existing color scheme like Dracula, Solarized, etc.]

## Testing
- Tested with JavaScript, TypeScript, Python, Rust, Markdown, JSON
- Verified contrast ratios meet WCAG AA standards
- Confirmed theme selection persists across restarts
```

### Example PR

See existing themes in `src/modules/editor/lib/themes.ts` for reference:
- **Tokyo Night** — Popular dark theme with purple accents
- **Nord** — Arctic-inspired bluish palette
- **GitHub** — Light theme matching GitHub's UI
- **Atom One** — Classic Atom editor theme

## Theme Design Tips

### 1. Start with a Base Theme

Don't reinvent the wheel. Many popular themes are open-source:
- **Dracula** — MIT license
- **Nord** — MIT license
- **Solarized** — MIT license
- **One Dark** — MIT license

Adapt these to CodeMirror 6's tag system.

### 2. Test with Real Code

Don't just use Lorem Ipsum. Test with:
- Complex TypeScript (generics, decorators, JSX)
- Nested JSON
- Python f-strings and type hints
- Rust lifetimes and macros

### 3. Check Edge Cases

- **Long lines** — Does horizontal scrolling look okay?
- **Deeply nested code** — Does indentation remain readable?
- **Search highlights** — Do they stand out against syntax colors?
- **Active line** — Is it visible but not distracting?
- **Selection** — Clear contrast with background and syntax?

### 4. Get Feedback

Post your theme in:
- **Discord**: https://discord.gg/tyveTUyEp7
- **GitHub Discussion**: Ask for theme feedback before PR
- **Twitter/X**: Share screenshot with #TeraxAI tag

### 5. Iterate

First version doesn't have to be perfect. Listen to feedback and refine.

## Resources

### Color Palette Generators
- **Coolors**: https://coolors.co/
- **Color Hunt**: https://colorhunt.co/
- **Adobe Color**: https://color.adobe.com/

### Existing Theme Galleries
- **VS Code Themes**: https://vscodethemes.com/
- **iTerm2 Color Schemes**: https://iterm2colorschemes.com/
- **Gogh**: https://gogh-co.github.io/Gogh/

### CodeMirror 6 Documentation
- **Theming Guide**: https://codemirror.net/examples/styling/
- **Highlight Tags**: https://lezer.codemirror.net/docs/ref/#highlight.tags

### Accessibility
- **WCAG Contrast Guidelines**: https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- **Contrast Checker**: https://webaim.org/resources/contrastchecker/

---

## FAQ

**Q: Can I submit a terminal color scheme?**  
A: Terminal theming isn't fully implemented yet. For now, focus on editor themes. Watch the ROADMAP.md for updates on terminal theming support.

**Q: Can I port my VS Code theme to Terax?**  
A: Yes! VS Code uses TextMate grammars; CodeMirror uses Lezer. The tag systems differ, but most themes can be adapted with some manual mapping.

**Q: How do I test my theme on different platforms?**  
A: Run `pnpm tauri dev` on macOS, Linux, and Windows if possible. If you only have one platform, mention this in your PR and ask for testing help.

**Q: Can I include custom fonts with my theme?**  
A: Not yet. Font selection is a global setting, not per-theme. This may be added in the future.

**Q: What if my theme name conflicts with an existing theme?**  
A: Choose a unique name. If porting an existing theme, add a suffix (e.g., "Dracula Pro", "Nord Extended").

---

**Questions or improvements?** Open an issue or discuss in [Discord](https://discord.gg/tyveTUyEp7).
