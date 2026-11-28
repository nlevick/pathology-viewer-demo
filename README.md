# Digital Pathology Viewer

I led frontend architecture and built the slide viewer for a digital pathology platform we took from greenfield through FDA 510(k) clearance. The viewer lets clinicians explore gigabyte-scale slides and annotate tissue in place.

## Slide review and annotation workflow

**1. Open slides from the slide tray.** From the slide tray, open multiple slides to view them side by side or open a single slide for a closer look.

![The full viewer shows six slides in a grid beside the slide tray, then switches to one slide](media/slide-tray.gif)

**2. Draw an annotation.** Trace the tissue boundary to mark the region of interest.

![The full viewer shows the annotation panel before a close-up follows the pointer tracing a blue outline around the tissue](media/annotation.gif)

**3. Refine the annotation.** Retrace part of the lower-left edge to bring the outline closer to the tissue boundary. The viewer updates the measured area when the edit is applied.

![Close-up of the lower-left edge shifting inward as it is retraced. The measured area changes from 0.319 to 0.317 mm².](media/node-edit.gif)

**4. Comment on the annotation.** Type a note directly beside the marked region.

![“Possible tumor” is typed into the comment field beside the blue annotation](media/annotation-comment.gif)

## Viewer architecture

In the React and TypeScript viewer, OpenSeadragon loaded the slide tiles and handled pan and zoom. A D3/SVG overlay handled drawing and node editing, keeping annotations anchored to the same tissue as the viewport changed. The production viewer handled up to 10,000 annotations.

When requirements grew to hundreds of thousands of complex annotations, I explored moving the overlay to the GPU while keeping OpenSeadragon responsible for tiles and navigation. [OpenSeadragon + deck.gl prototype](https://github.com/nlevick/osd-deckgl-prototype)
