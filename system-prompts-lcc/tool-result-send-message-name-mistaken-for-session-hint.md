<!--
name: 'Tool Result: SendMessage name mistaken for session hint'
description: >-
  Hint that no session matches the sent name and how to find the listed row's
  name and ref
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SEND_MESSAGE_NAME_MISTAKEN_FOR_SESSION_HINT_VAR_0
-->

No session is found by the name you sent to: it could be mistaken for another session's "name [session id]". If it is a listed session's title, run ${TOOL_RESULT_SEND_MESSAGE_NAME_MISTAKEN_FOR_SESSION_HINT_VAR_0}, find the row whose "titled" part matches (it prints brackets and quotation marks differently, cuts a long id to "…", and hides a title that still holds an id), and send to the name and [ref] that the row starts with.
