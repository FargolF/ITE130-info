# Copilot Instructions for AI Agents

## Project Overview
This is a simple HTML/CSS project for ITE130 students. The codebase consists of:
- `index2.html`: Main HTML file, basic structure only
- `style.css`: Stylesheet (not shown here, but expected to contain all CSS)
- `img/`: Directory for images
- `README.md`: Brief project info, includes basic git commands

## Key Patterns & Conventions
- **HTML Structure**: Minimal, semantic markup. Use `<head>` for meta, title, and links. Place all content within `<body>`.
- **CSS**: All styling should be in `style.css`. Do not use inline styles or `<style>` tags in HTML.
- **Images**: Store all images in the `img/` directory. Reference them with relative paths (e.g., `img/example.png`).
- **Meta Tags**: Use `<meta name="viewport" content="width=device-width, initial-scale=1.0">` for responsive design.

## Developer Workflows
- **No build tools**: This project is static. No build, test, or package scripts are present or required.
- **Git**: Use `git push origin main` to deploy changes. See `README.md` for more git commands.
- **Preview**: Open `index2.html` directly in a browser to view changes.

## Project-Specific Advice
- Keep HTML and CSS simple and readable for new students.
- Do not introduce JavaScript or advanced frameworks.
- Follow the file naming and directory structure as provided.
- If adding new pages, use the same conventions as `index2.html`.

## Example: Adding an Image
```html
<img src="img/myphoto.jpg" alt="Description of image">
```

## Example: Linking CSS
```html
<link rel="stylesheet" href="style.css">
```

## Reference Files
- `index2.html`: Main entry point
- `style.css`: All styles
- `img/`: All images
- `README.md`: Project and git info

---
If you are unsure about a pattern or workflow, keep it simple and consistent with the existing files. Ask for clarification if a new requirement is unclear.
