# Digital Pathology Viewer

As a staff frontend engineer, I led frontend architecture and built the slide viewer for a digital pathology platform we took from greenfield through FDA 510(k) clearance. The viewer lets clinicians explore gigabyte-scale slides and annotate tissue in place.

## How a clinician refines a contour

**1. Zoom into the tissue.** Navigate from the whole-slide view to the region of interest.

![Magnified tissue with the region of interest centered in the viewport](media/zoom.png)

**2. Draw a contour.** Trace the tissue boundary to mark the region of interest.

![Blue contour tracing the boundary of the tissue region](media/annotation.png)

**3. Refine the contour.** Drag the white corner node toward the lower-right corner to adjust the outline. The arrows mark the start and end positions.

![Two views of the blue contour at the same magnification. The white node starts along the bottom edge and ends at the lower-right corner.](media/node-edit.png)

**4. Zoom back out.** See the edited contour in the context of the whole slide.

![Whole-slide view with the edited blue contour still visible right of center](media/whole-slide.png)

## Viewer architecture

In the React and TypeScript viewer, OpenSeadragon loaded the slide tiles and handled pan and zoom. A D3/SVG overlay handled contour drawing and node editing, and kept annotations aligned with the tissue as the viewport changed.

I explored GPU rendering for larger annotation sets while keeping OpenSeadragon navigation in the [OpenSeadragon + deck.gl prototype](https://github.com/nlevick/osd-deckgl-prototype).
