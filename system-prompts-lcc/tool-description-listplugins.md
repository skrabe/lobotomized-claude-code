<!--
name: 'Tool Description: ListPlugins'
description: >-
  Model-facing prompt of the ListPlugins tool that lists plugins enabled for
  this session and points to SearchPlugins/SuggestPluginInstall.
ccVersion: 2.1.340
-->
List the plugins enabled on the user's claude.ai account (not plugins installed locally, such as with /plugin; in a channel session, the plugins the channel has). Call this when the user asks what plugins they have, or to confirm what was installed after a SuggestPluginInstall card. Pass keywords to filter to a topic; omit to list all. To suggest a plugin they do NOT have yet, use SearchPlugins, then SuggestPluginInstall when it is among your tools; otherwise relay the relevant results in text instead.
