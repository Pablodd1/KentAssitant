## 2026-02-18 - List View Actions
**Learning:** Generic action links in lists (like "Open Case" repeated 10 times) are a major accessibility barrier. Screen reader users can't easily tell which item they are acting on.
**Action:** Always append dynamic identifiers to `aria-label` (e.g., `aria-label={'Open case ' + c.caseCode}`) even if the visual text is generic.

## 2026-02-18 - Async Button Feedback
**Learning:** Users often double-click "Create" buttons because there's no immediate visual feedback.
**Action:** Always pair `disabled` state with a visible spinner (`Loader2`) and `aria-busy="true"` for async actions.
