# Copilot Instructions for This Codebase

## Project Overview
This project appears to be a simple HTML/CSS visual demo, likely for a creative or artistic web page. The main file is an HTML document (`html`) that references a CSS file (`yellow flowers.css`).

## Key Files
- `html`: Main HTML file containing the structure for a visual scene with flowers and a night background.
- `yellow flowers.css`: Referenced stylesheet (not present in the workspace, but expected for correct rendering).

## Structure and Patterns
- The HTML uses nested `<div>` elements with class names like `flowers`, `flowers==1`, and `flowers___leafs==1`. This suggests a BEM-inspired naming convention, but with double equals (`==`) and triple underscores (`___`), which is non-standard.
- There are some likely typos or non-standard attributes/classes:
  - The `<link>` tag uses `real` instead of `rel`.
  - There are two `<body>` tags, which is invalid HTML.
  - Class names use `==` and `___` instead of the more common BEM `__` and `--`.

## Recommendations for AI Agents
- **Preserve the unique class naming** when editing or generating new elements, unless standardization is requested.
- **Fix HTML errors** if asked to clean up or modernize the code (e.g., duplicate `<body>`, attribute typos).
- **Assume visual intent**: The structure is likely for a creative visual effect, so maintain the nested divs and class structure.
- **If adding CSS**, match the class names exactly as used in the HTML, including any non-standard patterns.
- **If asked to add interactivity**, use unobtrusive JavaScript and keep the visual structure intact.

## Example: Adding a New Flower
To add another flower, duplicate the `<div class="flowers flowers==1">...</div>` block, incrementing the class suffix as needed.

## Missing Files
- If `yellow flowers.css` is missing, prompt the user to provide it or generate a placeholder for visual testing.

---

_If you are unsure about a pattern or need clarification, ask the user for intent before making structural changes._
