---
name: xxd-panel-396
description: "XXD Panel 396｜Crayon Keepsake: keeps the photograph in the upper half and turns its subject and familiar objects into a naive frontal crayon drawing below, with wobbly lines, scribbled hatching, mostly unfilled forms, dabbed blush, and a few bright flat fills. A pale pink warm-white ground, high-key pastels, warm neighbouring hues and one cool accent frame a low, centred arrangement of enlarged focal objects and repeated little symbols, with a broad empty space above and small staggered handwritten notes at the sides naming things or actions in the photo. Outputs PNG top-bottom comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-396 or asks for a childlike crayon journal drawing, pastel doodles or handwritten keepsake poster from a photo."
---

# XXD Panel 396

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The photograph remains in the upper half; below it, the subject and familiar objects become a frontal, naive crayon drawing on a pale pinkish warm-white ground. Enlarge one object as the focal point and reduce the setting to repeated small symbols. Use wobbly lines, scribbled hatching, selective high-chroma flat fills and dabbed blush, leaving most of the subject unfilled so colour stays on the focal point and symbols. Let the hues follow the photograph while keeping a high-key pastel key, warm analogous colours and one cool accent. Keep the subject centred with a low centre of gravity and balanced sides; let the group reach the bottom edge, sink into the lower part of the design, and leave a broad empty area above without decoration. Place a few small handwritten notes at the subject's sides, staggered in stepped lines, each phrase in a soft colour as if from the same coloured pen. The notes name concrete objects or actions from the photograph, not reflections or lessons, and may use any language; Chinese text, when used, is in simplified characters. Reject realistic redraws, filled-in subjects, decorative additions in the empty upper space, crowded or unbalanced arrangements, text about abstract feelings, and lettering that is not handwritten.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-396/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-396-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
