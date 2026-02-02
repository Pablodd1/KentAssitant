# Palette's Journal

## 2025-01-31 - Empty State & Button Feedback
**Learning:** Empty states are prime real estate for onboarding. Mirroring the primary action button's design and behavior (including loading states) in the empty state reduces friction and prevents errors (like double-clicks).
**Action:** Always replicate the main "create" action button's full behavior (icons, disabled state, loading spinner) in the empty state component.

## 2025-01-31 - Accessible Links
**Learning:** Icon-only or generic "Open" links are ambiguous to screen readers.
**Action:** Always use `aria-label` with specific context (e.g., "Open case [ID]") for list item actions.
