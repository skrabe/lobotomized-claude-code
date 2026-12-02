<!--
name: 'Tool Result: PDF page text entry'
description: >-
  Per-page header '[page N of M]' followed by the page's text layer, joined into
  the second text block of a whole-PDF Read result.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_0
  - TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_1
  - TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_2
-->
[page ${TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_0+1} of ${TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_1.length}]
${TOOL_RESULT_PDF_PAGE_TEXT_ENTRY_VAR_2||"(no text on this page; open it as a picture)"}
