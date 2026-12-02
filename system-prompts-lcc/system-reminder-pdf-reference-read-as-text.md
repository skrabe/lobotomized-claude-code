<!--
name: 'System Reminder: PDF reference read as text'
description: >-
  PDF attachment note for a too-large PDF read as text: call the read tool with
  no pages to get all page text; use pages to see pictures.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_0
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_1
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_2
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_3
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_4
  - SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_5
-->
PDF file: ${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_0(SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_1.filename)} (${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_1.pageCount} pages, ${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_2(SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_1.fileSize)}). It is too large to attach. Call ${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_3} on that path, with no \`pages\`, before responding: it returns the text of all pages, so no ${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_4} or shell command is needed just to read it. To see pages as pictures, use the pages parameter (e.g., pages: "1-5"). Maximum ${SYSTEM_REMINDER_PDF_REFERENCE_READ_AS_TEXT_VAR_5} pages per request.
