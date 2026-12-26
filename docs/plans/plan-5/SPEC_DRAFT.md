# SPEC Draft — Super Genius Planner

**Plan ID:** plan-5

**Target Repo:** LAM211/planner-sandbox

**Risk Level:** low



## 1. Summary
Add an offline-only counter screen with increment and reset buttons, designed to be Capacitor-compatible using plain HTML/CSS/JS.

## 2. Assumptions
- The target repository is a static web or Capacitor project containing basic web assets.
- No external state management library or framework is required.
- Plain HTML, CSS, and JavaScript are sufficient.

## 3. Phases & Tasks
### P1 — Counter UI and Logic Implementation
Create the HTML structure, CSS styling, and JavaScript logic for the counter screen.
- **T01** Create Counter Markup and Styles (must)
- **T02** Implement Counter State and Event Handlers (must)

## 4. Weak Points & Fixes
- [p2/low] security: Unsanitized user input could theoretically cause issues if input fields are added later. → Fix: Use textContent instead of innerHTML when updating the counter display.
- [p3/low] maintainability: Monolithic scripts can become hard to maintain as features grow. → Fix: Keep modular separation between DOM manipulation and counter state logic.

## 5. Verification Checklist
- Counter increments correctly on button tap.
- Counter resets to zero when reset button is tapped.
- No external network requests or APIs are used.
- Protected paths remain untouched.

## 6. Open Questions
_None_