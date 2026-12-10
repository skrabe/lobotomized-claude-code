<!--
name: Project write retry existing document
description: >-
  Advises retrying a transient save failure while retaining the existing
  document.
ccVersion: 2.1.340
-->
 The doc at this path was not removed: it holds its old content, or the new content if the save went through late. Do not delete it to retry: this tool cannot undo a delete, and if the retry failed too, the doc would be lost. Try the same project_write again, up to two retries in total. If it still fails, tell the user that the new content was not saved, and offer it to them another way.
