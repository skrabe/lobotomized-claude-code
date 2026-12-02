<!--
name: 'System reminder: Projects project_read original option'
description: >-
  Critical system reminder that Projects project_read also takes original: true
  to save a document upload's original file locally and return its path
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_PROJECTS_PROJECT_READ_ORIGINAL_OPTION_VAR_0
  - SYSTEM_REMINDER_PROJECTS_PROJECT_READ_ORIGINAL_OPTION_VAR_1
-->
In this session, the ${SYSTEM_REMINDER_PROJECTS_PROJECT_READ_ORIGINAL_OPTION_VAR_0} tool's \`project_read\` also takes \`original: true\`, an option that is newer than the tool's definition above. It saves the original file of a document-kind upload (PDF, docx) to a local file and returns its path, in place of the extracted text. Pass it when the text does not carry what matters (layout, figures, scanned pages) or when the file itself is needed; the ${SYSTEM_REMINDER_PROJECTS_PROJECT_READ_ORIGINAL_OPTION_VAR_1} tool shows a PDF's pages.
