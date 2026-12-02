<!--
name: 'System Reminder: At-mention PDF read plainly guidance'
description: >-
  At-mention guidance to call the read tool on the PDF path(s) with no pages,
  since it returns small PDFs whole and text of longer ones.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_0
  - SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_1
  - SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_2
  - SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_3
-->
call ${SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_0} on ${SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_1.mentions.length===1?"that path":"each path"}, with no \`pages\`, before responding. ${SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_0} returns a PDF of up to ${SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_2} pages whole, and the text of all pages of a longer PDF, so no ${SYSTEM_REMINDER_AT_MENTION_PDF_READ_PLAINLY_GUIDANCE_VAR_3} or shell command is needed just to read it.
