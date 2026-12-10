<!--
name: Project write preserve document on retry
description: Warns against deleting an existing document to retry a failed save.
ccVersion: 2.1.340
-->
 The old doc at this path was not removed. Do not delete it to retry: this tool cannot undo a delete, and if the retry failed too, the doc would be lost. The new content may have been saved late as a second doc at this path. 
