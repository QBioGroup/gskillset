---
name: ppt-photo-restore
description: Restore photographed or scanned presentation slides into an ordered, readable PDF while preserving original visual content and avoiding destructive edits.
metadata:
  status: REVIEW
  version: 0.2.0-review
---

# PPT Photo Restore

## Purpose
Use this skill to turn photographs or scans of presentation slides into a clean, ordered PDF. Preserve evidence and visual content first; enhancement is secondary.

## Core principles
1. Never overwrite source images.
2. Treat source images as the ground truth.
3. Prefer conservative geometric and tonal correction over aggressive reconstruction.
4. Do not invent, redraw, or replace slide content unless the user explicitly requests it.
5. OCR is an auxiliary text layer, not a replacement for the visual page.
6. A technically generated PDF is not automatically a successful restoration; perform visual and structural validation.

## Workflow

### 1. Inventory and ordering
- Inventory all candidate source images before processing.
- Prefer reliable EXIF `DateTimeOriginal` when it exists and is internally consistent.
- If EXIF is missing or unreliable, use explicit user order, reliable filename sequence, or other project evidence.
- Filesystem modification time is only a fallback and must not be assumed to represent capture order.
- Record the selected ordering method when ambiguity matters.

### 2. Preserve originals
- Work on copies or derived files.
- Do not rename, delete, rotate in place, recompress, or otherwise modify original source images unless explicitly requested.
- Keep a mapping between each output page and its source image.

### 3. Detect the projected/slide region
- Detect slide boundaries conservatively.
- Use edges, quadrilateral geometry, brightness/contrast transitions, and page context together.
- Do not assume that a particular color identifies material outside the slide.
- If a banner, wall, stage, screen border, or other surrounding object is clearly outside the projected slide, it may be cropped.
- If the boundary is uncertain, retain extra surrounding pixels rather than risk deleting slide content.

### 4. Geometric correction
- Apply perspective correction only when the slide plane can be estimated with reasonable confidence.
- Avoid aggressive warping when corners or edges are ambiguous.
- Preserve charts, labels, legends, page numbers, logos, and annotations near page boundaries.
- Visually inspect suspicious or heavily corrected pages.

### 5. Image enhancement
- Use conservative exposure, contrast, white-balance, sharpening, and denoising adjustments.
- Avoid clipping highlights or shadows when this removes text or graphical information.
- Do not beautify at the cost of scientific or documentary fidelity.

### 6. OCR
- OCR may be added to improve searchability and text extraction.
- Preserve the restored image as the visible page.
- Do not silently replace formulas, symbols, scientific notation, tables, or multilingual text with uncertain OCR output.
- When OCR quality is important, spot-check representative pages containing:
  - Chinese and English text;
  - numbers and units;
  - abbreviations;
  - formulas or special symbols.
- If OCR is unreliable, state that limitation rather than treating searchability as proof of correctness.

### 7. PDF assembly
- Preserve page order and one-to-one source/page traceability unless the user requests another layout.
- Check page count, orientation, dimensions, and readability.
- Avoid unnecessary recompression of already marginal images.

## Acceptance gates
Before declaring completion, verify:
- source originals remain intact;
- output page count and order are correct;
- no meaningful slide content was cropped;
- perspective correction did not distort charts/text materially;
- representative pages are visually readable;
- OCR, if used, has been spot-checked and its limitations reported;
- output PDF opens successfully.

## Temporary-file safety
- Automatically delete only files that this workflow created during the current run and explicitly marked as temporary.
- Never infer that an existing PDF, image, OCR output, or intermediate-looking file is obsolete.
- Do not recursively clean directories or use broad wildcard deletion as part of routine cleanup.
- When ownership is uncertain, keep the file.

## Evidence and uncertainty
Separate:
- observed properties of source images;
- processing decisions;
- uncertain boundary/OCR judgments.

When confidence is low, preserve content and report uncertainty rather than making an irreversible edit.

## Validation status
Status: REVIEW

This skill has undergone structural review but has not completed regression validation against a representative photo set. Use conservatively and record issues rather than silently changing the skill during normal project work.
