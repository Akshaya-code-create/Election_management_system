# Frontend Accessibility & Keyboard Usability Guide

## Key Standards Implemented

1. **Keyboard Navigation & Focus Traps**:
   - All interactive controls (`Button`, `Input`, `Select`, `DataTable` pagination buttons, `Modal` close button) feature visible focus rings (`focus:ring-2 focus:ring-indigo-500`).
   - `Modal` listens for `Escape` key to close dialog and restores page scrolling on unmount.

2. **Accessible Form Controls**:
   - Every `Input` and `Select` component links `label` `htmlFor` with element `id`.
   - Error messages are associated with input states.

3. **High Contrast & Data Density**:
   - Neutral Slate backgrounds with high-contrast text ratios for legibility.
   - Status indicators utilize distinct badge background and border contrasts (`Emerald`, `Amber`, `Rose`, `Indigo`).
