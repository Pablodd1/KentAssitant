## 2024-05-23 - Repetitive Links & Dynamic ARIA Labels
**Learning:** Links in a list (like "Open Case") need unique accessible names to differentiate them for screen readers. Visual indicators like arrows feel more polished when they animate on hover using `group-hover`.
**Action:** Always append a unique identifier (like case code) to the `aria-label` of repetitive action buttons, and use `group-hover` for icon transitions.
