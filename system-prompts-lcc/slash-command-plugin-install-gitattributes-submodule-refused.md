<!--
name: '/plugin install: .gitattributes recorded as submodule'
description: >-
  Refusal when a repository's .gitattributes is recorded as a submodule rather
  than a file, so install contents could change.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_0
  - SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_1
  - SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_2
-->
Refusing to use this repository: ${SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_0(SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_1+SLASH_COMMAND_PLUGIN_INSTALL_GITATTRIBUTES_SUBMODULE_REFUSED_VAR_2)} is recorded as a submodule, not a file, so files outside its commit could change what gets installed. Ask the repository's maintainer to make it a regular file.
