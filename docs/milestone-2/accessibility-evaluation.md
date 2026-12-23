# Accessibility review — Milestone 2

**Status:** Preliminary visual review of the current Figma material. The team has not completed a physical-device or assistive-technology evaluation. This document does not claim WCAG conformance or accessibility certification.

## Scope and evidence

The review considers the current mobile main flow F01–F05 and the related AI explanation and recovery screens. The Figma page [09 · Prueba de lectura de la ficha de entrega](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=8-3600) provides three visual samples: 320 px at 100% text, 390 px at 100%, and 360 px at 200%. These are design samples, not browser or device test results.

![Annotated Figma reading-layout samples and the checks that remain unverified](evidence/A01-reading-layout-samples.png)

## Review checklist

| Check | Evidence and preliminary result | Status | Follow-up |
|---|---|---|---|
| Reflow at a narrow width | The 320 px Figma sample wraps the title, location and deadline into readable lines without visible overlap or clipped text. This is one detail-screen sample, not the full prototype. | Preliminary visual pass | Inspect every key screen at the target viewport on a device or browser. |
| Reflow at a wider mobile width | The 390 px sample keeps the same information grouping and visible labels. | Preliminary visual pass | Verify actual layout and scrolling in the implemented viewport. |
| Enlarged text | The 360 px / 200% sample stacks labels and values and shows the complete sample content. Its frame is 950 px high, so the real experience must preserve vertical scrolling and access to actions. | Partial | Test the implemented screen with text enlargement and confirm that navigation and primary actions remain reachable. |
| Status does not depend only on color | F04 uses words and icons as well as color for Pendiente, En revisión and Validado. | Preliminary visual pass | Check the full prototype and verify that every status has a text label. |
| Control size and labeling | Main controls are visibly labeled. The Figma metadata gives primary controls about 52 px height and return controls about 48 px in the reviewed screens. | Preliminary visual pass | Check touch accuracy and actual hit areas on a device. |
| Text and background contrast | Colors appear distinct in the mockup, but no contrast ratios were measured. | Not verified | Measure foreground/background pairs for body text, status labels, links and controls. |
| Keyboard order and focus visibility | The Figma prototype shows visual navigation but does not establish keyboard behavior or focus styling in an implemented interface. | Not verified in Figma | Test after implementation; record focus order and visible focus state. |
| Screen-reader names and reading order | Figma frames do not expose the semantic output of a production screen reader. | Not verifiable in Figma | Test the implemented interface with a screen reader and record labels, roles, order and announcements. |
| Full-page clipping and scrolling | The selected screenshots show the key content, but they do not establish behavior across every screen, device, browser or text setting. | Partial | Test the full flow at 320, 360 and 390 px, including enlarged text and the bottom of scrollable screens. |

## What can be concluded now

The Figma samples show that the selected requirement detail can reflow at 320 and 390 px and can be represented at 200% text without visible clipping in those static samples. The requirement statuses also use text and icons, so color is not the only cue in the reviewed list.

This is limited visual evidence. Contrast, full-screen scrolling, keyboard focus and screen-reader behavior remain unverified. Keep these items marked as pending until the implemented interface can be inspected.

## Evidence and recheck

- [Figma reading-layout samples](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=8-3600)
- [Figma usability review plan](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=8-474)
- [Main high-fidelity flow](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-2)
- [AI-assisted flow](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-352)

After a Figma change, record the affected screen, the check repeated, the outcome and a capture. After implementation, repeat the checks with the actual device/browser and assistive technology.


## Reinspection · 23 December 2026

The [F02 capture](evidence/2026-12-23-F02-simulated-signin.png) shows a visible simulation warning; [IA01](evidence/2026-12-23-IA01-source-date.png) and [FC15](evidence/2026-12-23-FC15-source-date.png) show the fictional source and date. These visual observations do not measure contrast, screen-reader behavior, touch accuracy or reflow on a device.
