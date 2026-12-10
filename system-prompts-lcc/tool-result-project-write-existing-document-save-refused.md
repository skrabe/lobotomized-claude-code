<!--
name: Project write existing save refused
description: Explains that a refused write kept the existing document unchanged.
ccVersion: 2.1.340
-->
 This call changed nothing: the doc at this path is still there. Do not delete it to retry: this tool cannot undo a delete, and if the retry failed too, the doc would be lost. Tell the user that this save did not go through, and offer the new content to them another way.
