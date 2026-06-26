# accessibility-audit

A Claude skill for auditing UI accessibility against WCAG 2.1 AA and AAA.

## What it does

Evaluates any UI for accessibility issues and produces a standalone HTML report with:
- **Overview tab** — verdict (PASS / FAIL / PARTIAL), issue cards by severity, AAA callout
- **Annotated page tab** — screenshot with lettered marker pins on each issue, hover tooltips

## Inputs supported

- **Screenshot / mockup** — upload an image and Claude reads it from disk directly
- **Live URL** — Claude fetches the HTML and audits the DOM
- **HTML/CSS code** — paste or share code directly

## WCAG coverage

Audits against WCAG 2.1 AA (required) and AAA (optional enhancements), across all four principles:
- Perceivable
- Operable
- Understandable
- Robust

## Output

A self-contained `.html` file with hardcoded CSS (no framework dependencies) that renders correctly in any browser.

## Usage

Install this skill in Claude Desktop, then:
- "Audit this URL for accessibility: https://example.com"
- Upload a screenshot and say "check this for accessibility issues"
- Paste HTML and ask "does this pass WCAG 2.1 AA?"
