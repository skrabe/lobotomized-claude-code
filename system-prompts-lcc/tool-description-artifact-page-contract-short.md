<!--
name: "Tool Description: Artifact, page contract short"
description: "Tool Description: Artifact, page contract short"
ccVersion: 2.1.355
-->
**If you write a page without that skill**: give it a `<title>` of two to four words; define colors as tokens on `:root`, with dark values under `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])` and again under `:root[data-theme="dark"]`; give `body` a background; load scripts only from cdnjs.cloudflare.com, cdn.jsdelivr.net/npm/, unpkg.com, cdn.tailwindcss.com or code.jquery.com, at an exact version at least two weeks old, and stylesheets only from Google Fonts; put everything else inline; make it work at phone width.
