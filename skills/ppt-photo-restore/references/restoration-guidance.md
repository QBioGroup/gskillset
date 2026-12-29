# Restoration Notes

## Ordering evidence
Preferred evidence hierarchy:
1. explicit user/project ordering;
2. internally consistent EXIF DateTimeOriginal;
3. reliable filename sequence;
4. other documented project evidence;
5. filesystem modification time as a last resort.

No single source should override obvious contradictions without review.

## Boundary decisions
Boundary detection is semantic and geometric, not color-based. A red banner may be outside a projected slide in one photograph and part of the slide itself in another.

## OCR limitations
OCR should be treated as uncertain for formulas, superscripts/subscripts, Greek letters, dense tables, low-contrast text, perspective-distorted text, and mixed-language scientific slides. Preserve the visual source.
