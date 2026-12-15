# Accessibility checklist

For the Accessibility axis. Based on WCAG 2.2 level AA, with native-platform notes at the end. A review of code cannot test with a screen reader, so every finding says what the code does and what a person using assistive technology would hit.

Rules:

- **Review only what the diff adds or changes.** Do not audit the whole page.
- **Say what you can't see.** Contrast cannot be judged from a token name; compute it when both colours are visible in the diff, otherwise ask. A missing label may be provided by a wrapper component: look before reporting.
- **Prefer a native element to an ARIA fix.** The best suggestion is usually a real `<button>`, `<a>`, `<label>`, `<ul>`, `<dialog>`, not another `role`. Wrong ARIA is worse than none.
- A repo's own accessibility standards or design-system components win.

## Weights

- **Blocking**: a person cannot complete a task. A control that cannot be reached or used by keyboard, a keyboard trap, an action with no accessible name, information shown only by colour, a modal that loses focus, a form that cannot be submitted or understood without sight or a mouse.
- **Should fix**: it can be done, but with real difficulty. Text contrast below 4.5:1 (3:1 for large text and UI parts), a missing alt on an informative image, headings out of order, an error not tied to its field, a missing focus style, a target under 24 by 24 CSS pixels.
- **Optional**: improvements. A clearer label, a better landmark, redundant ARIA.

## Check

**Structure and meaning**
- Interactive things are real elements: `button` for actions, `a` with `href` for navigation. A `div` or `span` with `onClick` is a finding.
- Headings, lists, tables, landmarks (`main`, `nav`, `header`) describe the page. One `h1`, no skipped levels, and heading tags chosen for meaning, not size.
- `lang` is set. Page or view has a title that says where you are.

**Names, labels, alternatives**
- Every control has an accessible name: visible text, `label`, `aria-label` or `aria-labelledby`. Icon-only buttons need one. The visible text is contained in the name.
- Every form field has a persistent `label`, not only a placeholder. Related fields are grouped (`fieldset` and `legend`). Use `autocomplete` for common personal data.
- Images: informative ones have alt text that says what matters; decorative ones have `alt=""`. Charts and icons that carry meaning have a text equivalent.

**Keyboard and focus**
- Everything usable with a mouse is usable with the keyboard, in a sensible order. No positive `tabindex`.
- Focus is visible. Never `outline: none` without a replacement.
- Opening a dialog, menu or route change moves focus in; closing returns it. Escape closes. Focus is trapped in a modal and nowhere else.
- No hover-only or drag-only actions without an alternative.

**Perceivable**
- Text 4.5:1 against its background, large text and UI boundaries 3:1. Colour is never the only signal (errors, status, links in text).
- Content reflows at 320 CSS pixels and with text zoomed to 200 percent. No fixed heights that clip text. Do not block zoom.
- Motion respects `prefers-reduced-motion`. Nothing flashes more than three times a second. Autoplay media can be paused.
- Video has captions; audio has a transcript.

**Dynamic content and forms**
- Errors are described in text, tied to the field (`aria-describedby`, `aria-invalid`), and announced. Say what went wrong and how to fix it.
- Status messages, toasts and async results use a live region (`role="status"`, `aria-live`) so they are announced without moving focus. Loading states are exposed too.
- Custom widgets (tabs, combobox, disclosure) follow the ARIA Authoring Practices pattern: the right roles, states (`aria-expanded`, `aria-selected`) and arrow-key behaviour. If a native element or the design system covers it, suggest that.
- Time limits can be extended. Re-entering data is not required.

## Native apps

- **SwiftUI and UIKit**: controls have `accessibilityLabel`, and `accessibilityHint` only where needed; custom views are grouped or combined sensibly; Dynamic Type works (no fixed font sizes or clipped text); targets are at least 44 by 44 points; state is not shown by colour alone; Reduce Motion and Increase Contrast are respected; focus order is logical for VoiceOver.
- **Android**: `contentDescription` on non-text controls, 48dp touch targets, TalkBack order, scalable text in `sp`.
