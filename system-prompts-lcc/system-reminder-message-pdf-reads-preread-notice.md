<!--
name: 'System Reminder: Message PDF reads pre-read notice'
description: >-
  Notice that PDFs attached to the message were read before the reply via calls
  the model did not make, their results show no pictures, and how to open pages
  or other PDFs.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_MESSAGE_PDF_READS_PREREAD_NOTICE_VAR_0
-->
Each PDF file named in a \`${SYSTEM_REMINDER_MESSAGE_PDF_READS_PREREAD_NOTICE_VAR_0}\` call that follows came with this message and was read before your reply. You did not make those calls. Their results show no pictures, charts or scanned pages. If the answer may be in a picture, a chart or a scanned page, open that page before you reply: call \`${SYSTEM_REMINDER_MESSAGE_PDF_READS_PREREAD_NOTICE_VAR_0}\` on that file with \`pages\` set to the page's number. The text of any other PDF of this message is not shown here. If the answer may be in it, call \`${SYSTEM_REMINDER_MESSAGE_PDF_READS_PREREAD_NOTICE_VAR_0}\` on its path, unless a note says that the file was deleted.
