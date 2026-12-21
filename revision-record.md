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

**Verification status:** This is a pull-request-style record based on the stated issue scenario. The revision has not been applied or browser-tested in this supplied project. Apply the focused change on the named branch and verify the result before treating this record as a completed pull request.

## Kept out of scope

- Warmer background colour request.
- Any visual redesign.
- Unrelated content or HTML changes.
- Backend or form-service integration.
