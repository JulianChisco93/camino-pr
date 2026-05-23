

## Redesign Perfil: Sections expand into inline forms

### Current state
The mind map shows 4 section nodes + ~19 individual child nodes, each opening a separate modal. It's cluttered and requires many clicks.

### New design
- **Keep**: Center PR card image + "Camino PR" label, 4 main section nodes (Informacion Personal, Servicios Canadienses, Vivienda, Documentacion Canadiense), SVG lines from sections to center, zoom/pan controls, mobile touch gestures.
- **Remove**: All child nodes and their connection lines from the mind map canvas.
- **Add**: When a section node is clicked, a **Sheet** (bottom drawer on mobile, side panel on desktop) slides open containing ALL the form fields for that section grouped together in a scrollable form. A "Done" button at the bottom saves and closes.

### Layout per section sheet

**Informacion Personal**: Age, Canadian Education, Foreign Education + WES, English Exam (type + 4 scores), French Exam (type + 4 scores), Canadian Work Experience, Foreign Work Experience, Marital Status (+ partner/children), Working Status.

**Servicios Canadienses**: Phone, Banking, Health Coverage, Credit Score.

**Vivienda**: Housing Type, Looking for Housing (+ budget/shared if yes), House Insurance.

**Documentacion Canadiense**: Immigration Status, Provincial ID (+ type if yes), SIN Number.

### Section completion indicator
Each section node shows a checkmark badge when all its fields are complete (reusing existing `isNodeComplete` logic).

### Technical changes

**File: `src/pages/ProfileBuilder.tsx`**
1. Remove child node rendering loop and child-to-section SVG lines.
2. Replace `activeModal` (string for child ID) with `activeSection` (string for section ID).
3. Make section nodes clickable (onClick opens sheet instead of drag-only).
4. Add a `<Sheet>` component per section containing all form fields previously spread across individual modal cases. Each sheet is a scrollable form with all inputs stacked vertically.
5. Remove `renderModalContent()` switch and replace with `renderSectionForm(sectionId)` that returns all fields for the given section.
6. Simplify `buildSections()` — children array still needed for `isNodeComplete` checks but no longer rendered on canvas.
7. Reposition the 4 section nodes closer to center in a cleaner layout (e.g., top/bottom/left/right of the PR card) since there are no child nodes to spread out.
8. Section nodes get a completion badge: green checkmark icon when all children are complete.

No other files modified. All existing form logic, translations, and save behavior preserved.

