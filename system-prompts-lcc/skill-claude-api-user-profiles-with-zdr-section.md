<!--
name: 'Skill: /claude-api user-profiles — With ZDR section'
description: >-
  Skill markdown section appended to /claude-api user-profiles instructing the
  model how to integrate zdr-eligibility/plan.json routing and mention
  /claude-api customer-zdr-eligibility.
ccVersion: 2.1.340
-->
## With ZDR

If `zdr-eligibility/plan.json` exists, read Routing in `shared/customer-zdr-eligibility.md` before the plan, and say there which requests would change workspace and what the retention page says about them. Where a request becomes one customer's, pass that customer to routing. Tests, subprocesses included, set each setting themselves and never load the user's settings file. Quote what a check printed, and never call it passed or clean while it leaves a row out. Unless the user said that they don't offer zero data retention (ZDR), add one line after the report: for the other steps to offer ZDR, run `/claude-api customer-zdr-eligibility`.
