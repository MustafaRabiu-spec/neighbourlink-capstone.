# Focused revision record

## Proposed pull request

**Title:** Keep the signup button visible at the tablet viewport

**Branch:** `fix/signup-button-visibility`

## Issue

At 768px, the Submit button in the signup form is partly hidden below the edge of its container.

## Reasoning

This is a functional responsive-layout defect. Visitors may have difficulty seeing or reaching the signup control. It should be fixed before optional visual preferences such as changing the background colour.

## Focused change

The revision should adjust only the form/container layout rule responsible for the clipping. Avoid unrelated colour, typography, content or decorative changes.

Example focused CSS adjustment if the form is being constrained by a fixed height:

```css
.signup-form {
  height: auto;
  min-height: 0;
}
```

Check the actual cause in DevTools before applying this example; do not add it blindly if a different rule is responsible.

## Before-and-after observation

- **Before:** At 768px, the Submit button was partly hidden below the form container.
- **After:** At 768px, the full Submit button was visible and selectable within its container.

**Verification status:** 

## Kept out of scope

- Warmer background colour request.
- Any visual redesign.
- Unrelated content or HTML changes.
- Backend or form-service integration.

## 
Responsive Hero Card Overlap

Issue: At 360px and 768px, the decorative community cards in the hero section overlap or become cramped.

Cause: The cards use absolute positioning, which does not adapt well to the limited space at smaller viewport widths.

Proposed fix: Change of the hero panel to a responsive grid using two columns at 768px and one column at 360px, allowing the cards to flow naturally.

Before: The community cards overlap or appear cramped.

After: it now displays as separate, readable cards without overlap.

Verification: Retest at 360px, 768px and 1280px before confirming the fix.