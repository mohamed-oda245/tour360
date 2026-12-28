# جولة ٣٦٠° - a 360° apartment tour

One HTML page that opens a four-room 360° walkthrough in the browser. Arabic interface,
drag to look around, hotspots between the rooms. Built on Pannellum. No build step, no
server, nothing sent anywhere.

Live: https://mohamed-oda245.github.io/tour360/

## What is in here

| File | What it is |
| --- | --- |
| `index.html` | The whole tour: Pannellum inlined, four equirectangular scenes (`room`, `bath`, `bath2`, `suite`), and the hotspots that link them |
| `room.jpg`, `bath.jpg`, `bath2.jpg`, `suite.jpg` | The four panoramas the page shows |

## Using it for a real property

Replace the four images with that property's own panoramas, keep the scene ids, and point
the hotspots at the rooms they lead to. The tour is one file, so it can be dropped on any
static host as it is.

## The photos

The four panoramas are CC0 images from Poly Haven, by Greg Zaal and Adrian Kubasa; the page
prints those credits along its bottom edge. They are demo images, not photographs of any
real listing, and nothing on the page is a measured figure.
