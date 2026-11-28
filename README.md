# Digital Pathology Viewer

I led frontend architecture and built the slide viewer for a digital pathology platform we took from greenfield through FDA 510(k) clearance. The viewer lets clinicians explore gigabyte-scale slides and annotate tissue in place.

## Slide review and annotation workflow

**1. Open slides from the slide tray.** Open multiple slides to view them side by side, then open a single slide from the tray for a closer look.

![The slide tray opens multiple views side by side, then opens one slide on its own](media/slide-tray.gif)

**2. Zoom into the tissue.** Navigate from the whole-slide view to the region of interest.

![The viewer zooms in and centers the region of interest](media/zoom.gif)

**3. Draw an annotation.** Trace the tissue boundary to mark the region of interest.

![A blue annotation takes shape as the pointer traces the tissue boundary](media/annotation.gif)

**4. Refine the annotation.** Drag the white corner node along the lower edge toward the right to adjust the outline.

![Close-up of the white node moving along the bottom of the blue annotation to the lower-right corner](media/node-edit.gif)

**5. Comment on the annotation.** Type a note directly beside the marked region.

![“Possible tumor” is typed into the comment field beside the blue annotation](media/annotation-comment.gif)

**6. Zoom back out.** See the edited annotation and its comment in the context of the whole slide.

![The view zooms out to show the whole slide with the edited annotation and comment still in place](media/whole-slide.gif)

## Viewer architecture

In the React and TypeScript viewer, OpenSeadragon loaded the slide tiles and handled pan and zoom. A D3/SVG overlay handled drawing and node editing, keeping annotations anchored to the same tissue as the viewport changed. The production viewer handled up to 10,000 annotations.

When requirements grew to hundreds of thousands of complex annotations, I explored moving the overlay to the GPU while keeping OpenSeadragon responsible for tiles and navigation. [OpenSeadragon + deck.gl prototype](https://github.com/nlevick/osd-deckgl-prototype)
