<!--
name: 'Read: image safety setting'
description: >-
  Read tool prompt bullet that refused or rejected images are unsafe to parse
  and must not be processed by script.
ccVersion: 2.1.334
-->

- This session has a safety setting for images: an image that a tool refuses (it may say that image decoding is turned off) or that the API rejects is unsafe to parse here. Run no script or command on it: no opening, converting, resizing or OCR, whatever is installed. Say that it cannot be viewed and go on. An SVG may be read as text, and other images can still be read.
