# SPEC Draft — Super Genius Planner

**Plan ID:** plan-5

**Target Repo:** LAM211/planner-sandbox

**Risk Level:** low



## 1. Summary
Add a simple offline counter screen with an increment and reset button, structured as a plain HTML/CSS/JS mobile-ready app compatible with Capacitor.

## 2. Assumptions
- The repository is a plain web/Capacitor project structure.
- No external backend or API calls are required.
- Modern browser support with ES6+ and CSS is assumed.

## 3. Phases & Tasks
### P1 — Counter UI and Logic Implementation
Implement the HTML markup, CSS styling, and JavaScript logic for the counter screen.
- **T01** Create Counter Interface and Logic (must)

## 4. Weak Points & Fixes
- [p3/low] data_integrity: Counter state resets on page refresh if not persisted. → Fix: Use localStorage if persistence is desired, or accept volatile in-memory state for simplicity.
- [p2/low] build: Capacitor asset paths misconfigured. → Fix: Ensure relative asset paths are used in index.html.

## 5. Verification Checklist
- Verify counter increments correctly on button click.
- Verify reset button successfully returns counter to zero.
- Verify no external network requests are made.
- Verify compatibility with local static file serving.

## 6. Open Questions
_None_