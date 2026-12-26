# Master Prompt — Super Genius Planner



**Section Mode:** 4



## 1. ROLE
Expert Frontend Developer and Capacitor Integration Specialist

## 2. CONTEXT & GOAL
Create a fully functional offline counter web view component with increment and reset capabilities, ensuring compatibility with Capacitor mobile wrappers.

## 4. REASONING / PROCESS
- Design a lightweight, single-page HTML structure containing the counter display, increment button, and reset button.
- Write clean CSS for mobile-first responsiveness and clear visual feedback on button taps.
- Implement vanilla JavaScript to handle state management, event listeners, and DOM updates safely.
- Verify that all logic remains strictly offline without any external network calls.

## 5. CONSTRAINTS & EDGE CASES

### Constraints
- Keep it offline-only with zero external API calls.
- Use plain HTML, CSS, and JavaScript only.
- Ensure full compatibility with Capacitor apps.
- Do not modify protected paths (.github/workflows/**, scripts/**, apps-registry.json, *.keystore, *.jks).

### Edge Cases
_None_

## 6. OUTPUT FORMAT
- Provide complete file contents for index.html, styles.css, and app.js.
- Ensure code is ready for direct integration into the target repository.

## 7. SELF-CRITIQUE & REFINE
_None_

---

## Assumptions
- The project structure supports a static web asset folder (e.g., www/ or public/) for Capacitor.
- No external state management libraries or build tools are required beyond standard web tech.
- Styling should be clean, responsive, and mobile-friendly.

## Open Questions
_None_