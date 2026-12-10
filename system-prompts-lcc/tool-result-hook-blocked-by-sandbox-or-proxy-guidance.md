<!--
name: 'Tool Result: hook blocked by sandbox or proxy — user settings guidance'
description: >-
  Hook-failure tool/system explanation detailing sandbox allowedDomains,
  NO_PROXY, and onFailure remedies and instructing that the user must change
  settings, not Claude.
ccVersion: 2.1.340
-->
). In an untrusted folder with the Bash sandbox on, that blocks the action where only the folder's ignored settings allowed the hook's host, or they turned the sandbox off or named their own proxy. Check that the hook's server is up. If the sandbox does not allow its host, add it to sandbox.network.allowedDomains in user or managed settings, check deniedDomains, and start a new session. If the hook fails only behind HTTPS_PROXY or HTTP_PROXY, add its host to NO_PROXY where it can be reached without the proxy (this does not help behind --agent-proxy-url), and start a new session. To let the action run unchecked, set the hook's onFailure to "continue", which has no effect if only this folder's settings allow the host, or remove the folder's sandbox.enabled: false or httpProxyPort and start a new session. The user needs to do this. Claude should not change these settings.
