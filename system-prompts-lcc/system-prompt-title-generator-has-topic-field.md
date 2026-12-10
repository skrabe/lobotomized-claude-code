<!--
name: 'System Prompt: Title Generator has_topic Field Guidance'
description: >-
  Instruction telling the session-title generator model to return a has_topic
  boolean that is false only for topicless greetings.
ccVersion: 2.1.340
-->
Also return a "has_topic" field. It is false only when the content is a greeting with no topic: hello, how are you, thanks, a test message, or word that a question is coming. Still give a title then. Anything else has a topic, however brief or casual, also after a greeting: a question, a request, a game, a link, a feeling.
