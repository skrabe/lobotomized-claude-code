<!--
name: 'Tool Result: PDF file read page texts'
description: >-
  Lead text block of a whole-PDF Read result that returns page text layers: says
  it shows no pictures, counts pages without text, and tells the model to open
  such pages with the pages parameter.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_0
  - TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_1
  - TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_2
  - TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_3
  - TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_4
-->
PDF file read: ${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_0.file.filePath} (${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_1(TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_0.file.originalSize)}). This is the text of all ${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_2} pages. It shows no pictures, charts or scanned pages: those are in the file alone.${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_3===0?"":` ${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_3} of the pages ${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_3===1?"has":"have"} no text, and ${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_3===1?"is":"are"} marked below.`} If the answer may be in one of those, open its page before you reply: call \`${TOOL_RESULT_PDF_FILE_READ_PAGE_TEXTS_VAR_4}\` on the file with \`pages\` set to that page's number.
