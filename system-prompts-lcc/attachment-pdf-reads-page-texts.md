<!--
name: 'Attachment: PDF reads page texts'
description: >-
  Lead text block of a message_pdf_reads attachment giving the PDF's page count
  and noting that pictures, charts and scanned pages are only in the file
ccVersion: 2.1.334
variables:
  - ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_0
  - ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_1
  - ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_2
  - ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_3
  - ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_4
-->
PDF file read: ${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_0} (${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_1(ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_2)}). This is the text of ${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_3===1?"its one page":`all ${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_3} pages`}. It shows no pictures, charts or scanned pages: those are in the file alone.${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_4===void 0?"":` ${ATTACHMENT_PDF_READS_PAGE_TEXTS_VAR_4}`}
