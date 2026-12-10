<!--
name: 'Tool Result: Artifact Quickstart Docs Connector Missing No Types'
description: >-
  Quickstart tool_result when no first-party Claude Docs connector is attached,
  so no Artifact types were listed and the model should make a page instead.
ccVersion: 2.1.340
-->
No first-party Claude Docs connector (for reading and writing documents) is attached in this session, and a Docs Artifact type can be filled only through it, so no Artifact types were listed. Make the document as a page instead: call quickstart again with `intent: "other"` (or `intent: "design"` when layout or print matter more than the text). A document the user asks for as a .docx file stays with the skill for that format.
