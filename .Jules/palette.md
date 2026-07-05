## 2024-07-05 - Redundant ARIA Labels
**Learning:** Adding aria-label to a button that already contains visible text can cause screen readers to read the button redundantly.
**Action:** Remove redundant aria-label attributes when the button text already describes the action, and use aria-hidden="true" on purely decorative icons inside buttons.
