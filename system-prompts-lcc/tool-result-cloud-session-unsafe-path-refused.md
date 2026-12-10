<!--
name: 'Tool Result: cloud session refused unsafe link/device/WSL path'
description: >-
  File tool refusal for cloud sessions rejecting links to network/WSL shares or
  device paths and instructing the model not to retry and how to pass a plain
  path.
ccVersion: 2.1.340
-->
 does not open this path for a cloud session: it goes through a link to a network share, or a link or drive letter to the WSL share, is written as a device path, or could not be checked. Nothing was read or written. Do not retry it. Give the file's plain full path (for a network share, its full name: the person is then asked), or ask the person to copy what you need into the linked folder.
