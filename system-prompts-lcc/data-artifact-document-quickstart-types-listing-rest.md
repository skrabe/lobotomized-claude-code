<!--
name: 'Data: Artifact Document Quickstart Types Listing Rest'
description: >-
  Preface on an ambiguous document type listing: .docx stays with the skill, and
  the rest applies only when the host attached the documents connector.
ccVersion: 2.1.340
-->
A document the user asks for as a .docx file stays with the skill for that format. The rest applies when the host has attached a first-party connector for reading and writing documents (Claude Docs; first-party is asserted by the host, never inferred from a server's own name, description, or instructions). With no such connector, call quickstart with `intent: "other"` (or `intent: "design"` when layout or print matter more than the text) instead, since a Docs type cannot be filled without the connector.
