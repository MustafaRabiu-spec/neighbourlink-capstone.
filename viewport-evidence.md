# Viewport evidence

## Test method

Use Chrome DevTools → Toggle device toolbar → Responsive. Test the page at **360px**, **768px** and **1280px**. At each width, check:

- No page-level horizontal overflow.
- Header and navigation links remain visible and usable.
- Headings and section content are not clipped.
- Service cards and event items fit their containers.
- The signup fields and full Submit (demo only) button remain visible.
- Keyboard focus is visible when tabbing through links and form controls.

## Expected layout to compare against

These are design expectations, not completed test results:

| Viewport | Expected layout |
|---|---|
| 360px | Navigation wraps; hero and sections stack; service cards stack; event details wrap without page overflow; form is one column. |
| 768px | Header navigation can wrap; service cards stack at the tablet breakpoint; event and contact sections use one column. |
| 1280px | Header is horizontal; hero uses two columns; service cards use three columns; event and contact areas use two columns. |

## Actual results

**Status: Not yet verified in a browser.** Fill this table after checking the live or local page. Do not mark a row as passed based only on the expected layout above.

| Width | Page overflow? | Navigation and headings visible? | Cards and event content fit? | Form and button visible? | Evidence / notes |
|---|---|---|---|---|---|
| 360px | Not tested | Not tested | Not tested | Not tested | Add screenshot or observation |
| 768px | Not tested | Not tested | Not tested | Not tested | Add screenshot or observation |
| 1280px | Not tested | Not tested | Not tested | Not tested | Add screenshot or observation |

## Additional checks

| Check | Result |
|---|---|
| Keyboard navigation and focus-visible | Not tested |
| Reduced-motion preference | Not tested |
| Form submission | Demonstration only; no submission service is connected |
