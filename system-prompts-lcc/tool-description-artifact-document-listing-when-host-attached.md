<!--
name: 'Tool Description: Artifact document listing when host attached'
description: >-
  Artifact guidance: a type listing matters for a document only when the Docs
  connector is attached. Start from a listed first-party Docs type; otherwise
  the document goes to the connector and its skill.
ccVersion: 2.1.340
variables:
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_0
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_1
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_2
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_4
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_5
  - TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_6
-->
That listing matters for a document only when the host has attached ${TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_0}. If one of its rows begins \`${TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_1("core",TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_2.document[0])}\` (a row opens with the type's first-party tier in brackets, when it has one, then its title in quotes), start from that type: publish with its \`type_url\`, a \`title\` (what the user called it, or a short descriptive name), no files and no \`auto_open\` (no write to the Artifact follows, so "after_first_write" would never open it); if none does, the document goes to the connector, and to its skill when one appears in your skill list. With no such connector, call quickstart with \`intent: "other"\` (or \`intent: "design"\` when layout or print matter more than the text); a Docs type cannot be filled without the connector, so do not start from one. A document the user asks for as a .docx file stays with the skill for that format.${TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_4}${TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_5} ${TOOL_DESCRIPTION_ARTIFACT_DOCUMENT_LISTING_WHEN_HOST_ATTACHED_VAR_6}
