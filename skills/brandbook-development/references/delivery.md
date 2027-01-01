# Brandbook delivery

Use the sections relevant to the requested assets and publication medium. During a review, assess the available evidence and identify checks that require access to the working guide or source files.

## Asset preparation

Preserve editable sources and derive variants from approved masters. Generate artwork for a missing asset or an intentional design change within the brief. Choose formats by content and intended use.

| Asset or use | Preparation decisions |
| --- | --- |
| Vector logo | Deliver vector artwork and its editable source. Keep native SVG shapes such as circles and rectangles unless the brief or output format calls for paths. For vector-only delivery, check previews and downloads for raster content, including embedded bitmaps. |
| Raster relief, light, or texture | Retain a lossless master and required transparency. Export the requested web formats with enough resolution for target display density. |
| Favicon | Select formats and dimensions supported by the target browsers. The guide's image format and the browser icon's format can differ. |
| Installation, PWA, or store icon | Consult the target platform's current requirements for shape, safe area, background, dimensions, and transparency. |
| Print | Use the agreed production process, color profile, dimensions, and printer specifications. Treat CMYK or spot-color values as unresolved when the production specification gives only HEX. |

Measure clear space from the edges specified for that logo variant in the brand's approved guide or annotated master. Account for any exclusions, such as a trademark symbol, and any clear space built into the file. When developing a new rule, choose a reference edge, such as the visible contour, and test the proposed spacing in a representative application. Use the same geometry for dimensioned diagrams and label schematic illustrations as such. For symbol-and-name combinations, define the relevant size relationship, spacing, alignment, and permitted arrangements in the project's units.

Establish minimum sizes by inspecting the actual mark on its intended surface and show the claimed boundary size among the examples. Give delivered variants, including monochrome versions when present, a visible selection rule and representative use. Compare theme variants side by side for optical weight and contrast.

For transparency and compression, inspect the alpha channel, ordinary compositing on representative backgrounds, edges, internal openings, and color at the intended size. Confirm whether a visible defect belongs to the file or its preview before altering the master.

Check which tokens and masters govern the published values. Use file metadata to verify the exports against them. Give each asset a distinguishable filename and state its use, theme or background, format, and dimensions. For recurring updates, derive the catalog from those sources and use repeatable exports with integrity checks. A one-off package can use a documented manual export.

Confirm permission to redistribute included third-party assets and font files. Link restricted resources at their authorized source.

## Typography

Define type roles with the family, weight, style, size, line height, and spacing they use. Compare how candidate typefaces express the intended character and whether their letterforms stay distinguishable at working sizes. Test actual titles, body text, labels, and data. For every required language, inspect glyph coverage and rendering in the weights and styles people will use, including Cyrillic when relevant. Check punctuation, diacritics, and the line breaks of long names and translations at real widths.

Choose numeral widths and forms by use. For example, check tabular figures for aligned columns and choose lining or old-style figures to suit the surrounding type. Render actual values with currency, decimals, and signs to verify alignment and spacing.

Specify the fallback and test with the primary font unavailable. Inspect missing glyphs, changes to line breaks or hierarchy, and overflow in constrained layouts. Check the terms for the exact font version and the intended installation, embedding, and redistribution. Document where readers can obtain the font and any applicable attribution or usage conditions.

## Guide presentation

Put frequent reader decisions near the entry point, with the rule, example, and actual downloadable files together. Make variants easy to compare. On a long web page, provide a table of contents and direct section links. Label intentional misuse in words as well as visually. Keep demonstrations of light and dark variants local to their examples unless the reader explicitly changes the product theme.

For a web guide, use semantic headings, keyboard access, visible focus, readable line lengths, and layouts that work on narrow screens. Give a standalone brand image an accessible name. An image beside the same brand name may be decorative. Report copying success only after the operation succeeds, and leave the value available for manual copying on failure.

Check contrast between the actual adjacent colors. Apply the relevant WCAG criteria to ordinary guide text and controls, including when they sit beside exempt logo text. In a multitone image, check representative areas where the colors meet and identify the tested conditions.

For PDF or other document delivery, check navigation, examples, and file references in the rendered document.

## Delivery checks

Select checks by the affected scope and medium. Correct observed defects within the authorized work and repeat the affected checks. Identify outcomes that require unavailable evidence.

| Area | Observable evidence |
| --- | --- |
| Files and package | Open copies of the delivered files with only the recipient's documented prerequisites. Check actual format, dimensions, transparency, and agreement with the master without the author's local fonts, paths, or editor settings. Inspect the extracted archive contents and the download link. |
| Real use | Inspect the mark at its claimed minimum size, on target backgrounds, and in the way recipients embed or place it. For SVG delivered for an HTML `<img>` or CSS background, load the shipped file in that context and look for missing fonts, styles, or artwork and clipped bounds. When a favicon is in scope, check it in the browser tab under the tab's own theme. |
| Values and rights | Trace published values to their current sources. Check that links reach the stated material and included third-party files have applicable redistribution terms. |
| Web guide | Exercise relevant themes, narrow layouts, keyboard operation, direct section links, back navigation, copying success/failure, and downloads. Downloaded contents must match the named resources. |
| Document guide | Render and inspect the final pages, including examples, page boundaries, navigation, and resource links. Check production specifications when print is in scope. |

## Reader handoff

To test independent use of the guide, ask a representative reader, such as a designer, to produce a real application that is absent from the worked examples. Let them choose a variant, obtain its file, and apply the guide without coaching. Check the result against the applicable rules and observe where missing guidance or resources forced a guess or a request for help.

Report which technical, visual, and reader checks ran and under what conditions. When no reader is available, label the evidence as an expert walkthrough. Use screenshots as evidence of the captured appearance, and check interactions or downloads in the delivered guide. For the brand audience's perception or recognition, use the [audience checks](concept.md#check-perception-and-recognition).
