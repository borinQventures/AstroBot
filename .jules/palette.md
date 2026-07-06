## 2024-07-06 - Improve clear filter buttons accessibility
**Learning:** Adding `aria-label` to buttons that already contain descriptive visible text causes screen readers to announce the label redundantly.
**Action:** Avoid redundant `aria-label` attributes on buttons with descriptive visible text. Add `aria-hidden="true"` to purely decorative icons (like FontAwesome `<i>` tags) inside buttons so they aren't parsed incorrectly by screen readers.
