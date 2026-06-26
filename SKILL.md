---
name: accessibility-audit
description: >
  Use this skill whenever the user wants to evaluate, audit, check, or review the accessibility
  of a UI. Triggers include: uploading a design mockup or screenshot and asking about accessibility,
  sharing a URL to audit, pasting HTML/CSS code for review, or any mention of WCAG, a11y,
  screen readers, color contrast, keyboard navigation, or accessibility compliance.
  Also trigger when the user asks "is this accessible?", "does this pass accessibility?",
  or "check this for accessibility issues." Use even if the user just uploads an image and
  mentions accessibility in passing.
---

# Accessibility Audit Skill

Evaluates UI accessibility across three input types — image mockups, live URLs, and HTML/CSS code —
and produces a concise pass/fail summary against WCAG 2.1 AA and AAA criteria.

## Input Detection

Determine input type from context:

- **Image/mockup**: User uploads a screenshot, Figma export, or design file
- **URL**: User shares a link to a live web page
- **HTML/CSS code**: User pastes or shares code directly

Multiple input types may be combined (e.g. a URL + a screenshot). Audit each one.

---

## Step 1: Gather Input

### Image/Mockup
Analyze the image directly. Note: static images can't reveal dynamic behavior (focus order,
keyboard traps, ARIA), so flag these as "unable to assess — static image" rather than pass or fail.

### Live URL
Use `web_fetch` to retrieve the page HTML. Parse the DOM for semantic structure, ARIA attributes,
alt text, form labels, lang attribute, and other auditable elements. Note that JS-rendered content
may be incomplete.

### HTML/CSS Code
Analyze the provided code directly in context.

---

## Step 2: Audit Checklist

Evaluate each criterion below. Mark each as:
- ✅ **Pass** — clearly meets the criterion
- ❌ **Fail** — clearly violates the criterion (note the specific issue)
- ⚠️ **Partial** — partially met or conditionally passing
- 🔍 **Unable to assess** — not determinable from the input (explain why)

### Perceivable

| # | Criterion | Level |
|---|-----------|-------|
| 1.1.1 | All non-text content has a text alternative (alt text on images, icons, etc.) | AA |
| 1.2.x | Time-based media (video/audio) has captions or transcripts | AA |
| 1.3.1 | Info and relationships conveyed visually are also conveyed programmatically (semantic HTML, ARIA) | AA |
| 1.3.2 | Meaningful reading order is preserved in the DOM | AA |
| 1.3.3 | Instructions don't rely solely on sensory characteristics (shape, color, position) | AA |
| 1.3.4 | Content doesn't restrict orientation (portrait/landscape) | AA |
| 1.3.5 | Input fields identify their purpose (autocomplete attributes) | AA |
| 1.4.1 | Color is not the only way to convey information | AA |
| 1.4.2 | No auto-playing audio longer than 3 seconds without a control | AA |
| 1.4.3 | Text contrast ratio ≥ 4.5:1 (or 3:1 for large text) | AA |
| 1.4.4 | Text can be resized to 200% without loss of content | AA |
| 1.4.5 | Text used instead of images of text (except logos) | AA |
| 1.4.6 | Text contrast ratio ≥ 7:1 (or 4.5:1 for large text) | AAA |
| 1.4.10 | Content reflows at 320px width without horizontal scrolling | AA |
| 1.4.11 | Non-text UI components have contrast ratio ≥ 3:1 | AA |
| 1.4.12 | No loss of content with increased text spacing | AA |
| 1.4.13 | Hover/focus-triggered content is dismissible, hoverable, persistent | AA |

### Operable

| # | Criterion | Level |
|---|-----------|-------|
| 2.1.1 | All functionality is keyboard accessible | AA |
| 2.1.2 | No keyboard traps | AA |
| 2.1.3 | All functionality available via keyboard (no exceptions) | AAA |
| 2.2.x | Sufficient time given for time-limited content; auto-updates can be paused | AA |
| 2.3.x | No content flashes more than 3 times per second | AA |
| 2.4.1 | Skip navigation / bypass blocks available | AA |
| 2.4.2 | Pages have descriptive titles | AA |
| 2.4.3 | Focus order is logical and meaningful | AA |
| 2.4.4 | Link purpose is clear from link text or context | AA |
| 2.4.5 | Multiple ways to find pages (search, sitemap, etc.) | AA |
| 2.4.6 | Headings and labels are descriptive | AA |
| 2.4.7 | Keyboard focus is visible | AA |
| 2.4.9 | Link purpose is clear from link text alone | AAA |
| 2.4.11 | Focus visible (enhanced — minimum area) | AA (2.2) |
| 2.5.3 | Labels match or include visible text (accessible name) | AA |
| 2.5.4 | Functionality via motion has alternative input | AA |

### Understandable

| # | Criterion | Level |
|---|-----------|-------|
| 3.1.1 | Page language is set (`lang` attribute) | AA |
| 3.1.2 | Language of passages in other languages is identified | AA |
| 3.2.1 | No context change on focus | AA |
| 3.2.2 | No context change on input (unless user is warned) | AA |
| 3.2.3 | Navigation is consistent across pages | AA |
| 3.2.4 | Components that do the same thing are labeled consistently | AA |
| 3.3.1 | Errors are identified and described | AA |
| 3.3.2 | Labels or instructions provided for inputs | AA |
| 3.3.3 | Error suggestions provided when possible | AA |
| 3.3.4 | Important submissions are reversible, checked, or confirmable | AA |

### Robust

| # | Criterion | Level |
|---|-----------|-------|
| 4.1.1 | HTML is valid / well-formed (no duplicate IDs, proper nesting) | AA |
| 4.1.2 | UI components have name, role, value exposed to assistive tech | AA |
| 4.1.3 | Status messages can be programmatically determined (ARIA live regions) | AA |

---

## Step 3: Handling the screenshot

If the user uploads a screenshot or mockup image, read it directly from `/mnt/user-data/uploads/` using Python + PIL. Do not use the browser tool or ask for re-upload.

```python
from PIL import Image
import base64, io

img = Image.open('/mnt/user-data/uploads/FILENAME.png').convert('RGB')
w, h = img.size
img = img.resize((900, int(h * 900 / w)), Image.LANCZOS)
buf = io.BytesIO()
img.save(buf, format='JPEG', quality=55)
img_src = 'data:image/jpeg;base64,' + base64.b64encode(buf.getvalue()).decode()
```

Embed `img_src` directly into the HTML output as the `src` of the annotated screenshot `<img>` tag.

If no screenshot is provided, use an upload drop zone (see HTML template below).

---

## Step 4: Output Format

Produce a **standalone HTML file** saved to `/mnt/user-data/outputs/accessibility-audit.html` and presented with `present_files`. Do not use `show_widget` — the widget iframe injects CSS variables that break in standalone files.

The HTML must be fully self-contained: all CSS inline in a `<style>` block, no external dependencies, no CSS variables.

### HTML structure

Two tabs: **Overview** and **Annotated page**.

#### Color palette (hardcoded, no CSS variables)
- Page bg: `#f5f5f3`, text: `#1a1a18`, secondary text: `#555`, muted: `#999`
- Card bg: `white`, border: `#e5e5e3`, border-radius: `8px` cards, `12px` image
- Fail red: `#c0392b` (bg `#fef0ee`, border `#e8b0aa`, text `#8b2018`)
- Warn amber: `#c8900a` (bg `#fef9ec`, border `#f0d080`, text `#7a5c00`)
- Pass green: `#1a7a4a` (bg `#edf7f2`, border `#8fd4b0`, text `#0f5c34`)
- Unable: `#888` (bg `#f5f5f5`, border `#ddd`)
- AAA callout: bg `#f5f3ff`, border `#c8bff5`, text `#3a2a7a`

#### Overview tab
- Verdict banner: colored bg + bold badge (PASS/FAIL/PARTIAL) + one-line summary
- Stats row: 4 cards (failures, warnings, unable to assess, passing) with large colored numbers
- Issue sections: Failures, Warnings, Unable to assess, Passing
- Each issue: colored dot + bold title + description + chips (level + WCAG principle)
- AAA callout box at the bottom in purple tint

#### Annotated page tab
- Legend (red/amber/gray dots)
- If screenshot available: embed as base64 `<img>` with `position: relative` wrapper
- If no screenshot: file upload drop zone with `<input type="file" accept="image/*">`
- Marker pins: `position: absolute`, `transform: translate(-50%,-50%)`, circle with letter
- Tooltip on hover: appears above marker (flip below if near top), clamped horizontally
- Tooltip flip logic: if `markerTop - containerTop < TIP_H + 16`, show below instead

#### Annotation coordinates
Before writing the HTML, think through where each issue appears on the page and assign x/y percentages (0–100%):
- Top nav/header: y ≈ 3–10%
- Form fields: y based on vertical position, x based on left/right column
- Footer: y ≈ 88–95%

Assign letter IDs (A, B, C…). Red markers for failures, amber for warnings, gray for unable-to-assess.

#### Verdict logic
- **PASS**: all AA criteria pass or unable to assess
- **FAIL**: one or more AA criteria fail
- **PARTIAL**: mixed — some fail, some pass

#### Issue fields
- Colored dot (red/amber/green/gray)
- Criterion ID + short title (bold)
- 1–2 sentence plain-language description of the specific problem found
- Chips: AA/AAA level + WCAG principle

#### AAA section
At the bottom of Overview, a purple-tinted callout: "AAA — going beyond compliance" with findings framed as optional enhancements, not failures.

---

## Notes on Static Image Audits

When auditing a mockup or screenshot, many criteria can only be partially assessed visually:

**Can assess from image:**
- Color contrast (use reasoning about apparent colors; flag if uncertain)
- Use of color as sole indicator
- Presence of visible labels, placeholder text vs labels
- Heading hierarchy (if text sizes are visible)
- Image alt text (cannot verify — flag as unable to assess)
- Focus indicators (only if shown in the image)
- Text alternatives for icons

**Cannot assess from image — always mark as 🔍:**
- Keyboard accessibility
- Screen reader compatibility / ARIA
- DOM order
- lang attribute
- Dynamic behaviors (modals, tooltips, errors)
- Video/audio alternatives

Be honest about limitations. Don't assume something passes just because it's not visible in the image.
