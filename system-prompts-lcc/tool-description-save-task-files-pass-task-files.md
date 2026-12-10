<!--
name: 'Tool Description: Save task files arguments'
description: >-
  Shared sentence on passing task_id and each file's id, name and size from
  get_task
ccVersion: 2.1.340
-->
Save files that a task produced into this chat's container, where this session's shell commands and file tools work. Pass the task's task_id and, for up to 20 of its files, the file's id, the name it is saved as and its size in bytes, each exactly as a get_task answer for that task gave them earlier in this session: the saved-as name is the name the task gave the file, made safe as a file name, and the answer's note spells it out where the two differ or the name is long. Each file is saved in this chat's task-files folder in the container under that name, with a number added if the name is taken; nothing is overwritten. A saved file stays while the chat's container keeps its disk, so a later turn may find it gone. The person is asked to approve every call. The answer says where each file was saved, or why it was not.
