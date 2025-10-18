# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **static HTML mockup** for "Project Virtuele Assistent" (Virtual Assistant Project) - a deployment wizard for configuring AI assistants for Dutch government organizations. The mockup demonstrates a multi-step form interface following Rijkshuisstijl (Dutch government design standards).

## Architecture

### Single-File Application
The entire application is contained in `mockup.html` - a self-contained HTML file with embedded CSS and JavaScript. This is intentionally monolithic for mockup purposes.

**Structure:**
- **HTML (lines 1-430)**: Semantic markup with ARIA accessibility features
- **CSS (lines 8-429)**: Rijkshuisstijl-compliant design system with WCAG 2.1 AA compliance
- **JavaScript (lines 873-1059)**: Form validation, state management, and UI transitions

### Key Components

**1. Page Header (lines 437-459)**
- Two-tier header: logo bar + title bar
- Uses official Rijksoverheid styling with blue accent (#01689B)

**2. Configuration Form (lines 473-720)**
Six sections collecting bot configuration:
- Section 1: Purpose and function (description, audience, tone)
- Section 2: Bot identity (name, organization)
- Section 3: Knowledge sources (checkboxes with conditional URL field)
- Section 4: AI model and infrastructure selection
- Section 5: Deployment channels (website, Teams, WhatsApp, etc.)
- Section 6: Additional settings (language, escalation)

**3. Summary Screen (lines 722-825)**
- Initially hidden (`.hidden` class)
- Displays all configuration choices for review
- Two action buttons: back to form or start deployment

**4. JavaScript Behavior (lines 873-1059)**
- Conditional field visibility (URL field shows when URLs checkbox checked)
- Label mapping objects for human-readable summary
- Form validation (requires at least one knowledge source and deployment channel)
- Screen transitions between form and summary
- Mock deployment alert

## Development Commands

### Running Locally
This is a static HTML file. Open directly in browser or use Live Server:

```bash
# If using VS Code Live Server extension (configured on port 5501)
# Right-click mockup.html → "Open with Live Server"
```

No build process, dependencies, or compilation required.

## Design System

### Rijkshuisstijl Compliance
The mockup follows official Dutch government design standards:

**Colors:**
- Primary blue: `#01689B` (buttons, borders, accents)
- Dark blue: `#154273` (headings, text)
- Background: `#F3F3F3`
- Surface (cards): `#FFFFFF`

**Typography:**
- Base font size: 18px (increased for readability)
- Headings: Bold, hierarchical sizing (h1: 2rem, h2: 1.875rem, h3: 1.5rem)
- Font family: 'RO Sans' (Rijksoverheid Sans) with fallbacks

**WCAG 2.1 AA Compliance:**
- Minimum touch targets: 48px (line 196, 230, 262)
- Color contrast ratios meet AA standards
- Skip link for keyboard navigation (lines 413-428)
- Semantic HTML with ARIA labels
- Screen reader text (`.sr-only` class)

## Form Validation Logic

**Client-side validation (lines 940-978):**
1. Browser validates required fields automatically
2. Custom validation ensures at least one checkbox selected per group
3. Conditional validation: if URLs checkbox selected, URL textarea must not be empty
4. Focus management on validation errors

**Key validation points:**
- Line 963-966: Knowledge sources validation
- Line 968-971: Deployment channels validation
- Line 974-978: Conditional URL validation

## State Management

State is managed through DOM manipulation:

1. **Form data collection** (line 944): `FormData` API
2. **Screen transitions** (lines 1031-1032): CSS class toggling
3. **Conditional rendering** (lines 875-883): URL field visibility
4. **Summary population** (lines 981-1028): Direct DOM updates

No framework used - vanilla JavaScript for simplicity.

## Label Mapping

The `labels` object (lines 886-938) maps form values to user-friendly Dutch text. This is critical for the summary screen readability. When adding new form options, update the corresponding label mapping.

## Extension Points

If converting this mockup to a production application:

1. **Backend Integration**: Replace `deployButton` alert (line 1047) with actual API call to deployment service
2. **Form Persistence**: Add localStorage or session management for draft configurations
3. **Component Extraction**: Split monolithic file into HTML, CSS, and JS modules
4. **Framework Migration**: Consider Vue.js or React for complex state management
5. **Validation Library**: Implement more robust validation (e.g., URL format checking)

## Accessibility Features

- Skip link to main content (line 434)
- ARIA labels on checkboxes (line 568)
- Semantic fieldsets and legends (line 567-568)
- Focus management and keyboard navigation support
- Screen reader announcements via `.sr-only` class (lines 400-410)
- High contrast focus indicators (lines 199-205)

## File Structure

```
VA mockup/
├── .vscode/
│   └── settings.json         # Live Server port configuration
└── mockup.html               # Complete application
```

## Important Notes

- This is a **mockup only** - deployment functionality is simulated via alert dialog
- No actual backend integration exists
- All form submissions are prevented and handled client-side
- The wizard flow is: Form → Summary → Mock Deployment Alert
- URL validation only checks for non-empty input, not URL format validity
