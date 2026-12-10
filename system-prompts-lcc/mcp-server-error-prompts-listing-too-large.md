<!--
name: 'MCP Server Error: Prompts Listing Too Large'
description: >-
  MCP error explaining a server's prompts/list response exceeded the 16 MB or 1M
  costly-normalization-character cap and must list fewer or shorter prompts.
ccVersion: 2.1.340
-->
 prompts: the listing is too large. Only about the first 16 MB of a listing is used (less if it has many small values), and only about 1 million characters that are costly to normalize: combining marks, full-width forms, emoji and the like anywhere, and a tool's or prompt's name that is not all ASCII. The server must list fewer or shorter prompts to get them back.
