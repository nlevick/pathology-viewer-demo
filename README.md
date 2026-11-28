# Digital Pathology Viewer

I led frontend architecture and built the whole-slide digital pathology platform viewer from zero through FDA 510(k)-cleared releases. Clinicians can use it to compare scanned slides from the same case, measure regions of interest, and comment directly on annotations.

## Slide review and annotation workflow

**1. Open slides.** From the slide tray, open multiple slides to view them side by side or open a single slide for a closer look.

![The full viewer shows six slides in a grid beside the slide tray, then switches to one slide](media/slide-tray.gif)

**2. Draw an annotation.** Trace the tissue boundary to mark the region of interest.

![The pointer draws a blue annotation around the tissue while the annotations panel stays visible on the right](media/annotation.gif)

**3. Edit the annotation.** Retrace part of the lower-left edge to bring the outline closer to the tissue boundary. The viewer updates the measured area when the edit is applied.

![The pointer retraces the lower-left edge. In the annotations panel, the measured area changes from 0.319 to 0.317 mm².](media/node-edit.gif)

**4. Comment on the annotation.** Type a note directly beside the marked region.

![A comment is typed beside the blue annotation and appears in its row in the annotations panel](media/annotation-comment.gif)

## Viewer architecture

In the React and TypeScript viewer, OpenSeadragon loads the slide tiles and handles pan and zoom. A D3/SVG overlay handles drawing and node editing, keeping annotations anchored to the same tissue as the viewport changed. The production viewer loads up to 10,000 annotations.

When requirements grew to hundreds of thousands of complex annotations, I explored moving the overlay to the GPU while keeping OpenSeadragon responsible for tiles and navigation. [OpenSeadragon + deck.gl prototype](https://github.com/nlevick/osd-deckgl-prototype)
