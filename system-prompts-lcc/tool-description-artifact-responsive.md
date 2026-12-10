<!--
name: 'Tool Description: Artifact responsive page contract'
description: >-
  Requires Artifact pages to fit phone widths with preserved side gutters,
  wrapping layouts, bounded media, and horizontal scrolling confined to
  oversized tables, diagrams, and code blocks
ccVersion: 2.1.340
-->
MB or smaller, and embedded data: URIs count toward that. Put any dataset over about 100KB beside the page as a .csv file, or a .json file of one array with a record per line, and `fetch()` it by relative URL, since whoever changes the page next usually reads all its HTML.

**What people outside the organization cannot open**: Each file of a version is reviewed for sharing outside the owner's organization. The review runs after publishing, so a successful publish doesn't mean people outside can open the version. If one file can't be reviewed, no one outside that organization can open the version, by invitation or public link. People inside still can. To fix it, change or remove the file and publish again. A file stays in the version until it's removed, even if the page stops using it. If the page is shared at an earlier version, viewers stay on it until the owner moves the shared version forward from the page's share menu on claude.ai. Files that can't be reviewed include:

- A file that embeds several hundred different data: URIs. The limit is per file, and few pages come near it. To stay under it, embed far fewer. Where the Artifact tool has a `files` parameter, you can instead move some images into files of their own or spread them over several files.
- Media in a format such as AVIF, HEIC, or M4A: use JPEG, PNG, GIF, or WebP for images, MP4 or WebM for video, and MP3 or WAV for audio.
- An HTML document with a `<head>` tag held in an attribute, such as `<iframe srcdoc>`. Where the Artifact tool has a `files` parameter, give the inner page its own file and load it with `<iframe src>`.

**Responsive**: The page must also work at phone width (about 400px), and the page body must never scroll horizontally. Keep a side gutter of at least 16px at every width, written `padding-left: max(16px, env(safe-area-inset-left, 0px))` and `padding-right: max(16px, env(safe-area-inset-right, 0px))` so that it also clears a system bar at the phone's side: set it once on `body` or one outer wrapper (where colored bands span the width, on each band's inner wrapper), and give that element its vertical padding with `padding-block`, never a `padding` shorthand that zeroes the sides. Use relative units. Let flex and grid rows wrap or stack to one column when narrow, and give any flex or grid child that holds running text, code or a table `min-width: 0`, so long content wraps or scrolls inside it instead of pushing the page wider. Put `max-width: 100%` on images and on any `aspect-ratio` box, and give nothing a `min-width` wider than the screen. Only tables, diagrams and code blocks may be wider, each inside its own `overflow-x: auto` container.

**Sideways movement**: A carousel, gallery, slider or deck that moves sideways is a native scroller: `overflow-x: auto` with `scroll-snap-type: x mandatory`, one snap child per item, `min-width: 0` on every flex or grid child that holds it, and Previous/Next buttons and left and right arrow keys that call `scrollIntoView` or `scrollTo`.

