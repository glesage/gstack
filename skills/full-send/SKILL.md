---
name: full-send
description: From product requirement to code ready to merge
---

# Goal
Given product requirements, you will research, plan, implement, test and publish the code with a pull request ready to merge

# Steps
1. Clarify
2. Plan
3. Build
4. Test
5. Simplify
6. Push and make PR
7. Babysit

# Requirements
Stop only to ask the user clarifying questions, do NOT stop until every step is complete
If a plan is already present, skip steps 1-2

# What to do for each step
1. Clarify: Ask me clarifying questions around the product requirements, keep it to a minimum and only if necessary. Take inspiration from /grill-me skill
2. Plan: Use /plan skill, output the plan file link in chat for record
3. Build: Use /implement skill
4. Test: Run targeted tests and fix any issues that arise (unit, integration and e2e). If this change is visual, also test it in a browser and take screenshots of proof that it is working.
5. Simplify: Use /simplify skill, if changes are recommended, go back to running step 3. to implement, then test, then visual, then back to simplify. Do NOT keep going to step 6 if there are relevant recommendations or suggestions from simplify.
6. Push and make PR: /push and /pram but keep it in draft
7. Babysit: monitor the PR and address any comments that the automated review system suggests, resolve them once done or if irrelevant. End once the PR has passed all required checks

# Subagents
Use subagents to speed up work that can be done in parallel, avoid overloading the context, or if the task is complex. Follow the guidelines from the skills loaded.

Big models: Fable 5.2 (Claude), Astra 6.2 (Codex), Gemeni Neon (Cursor)
Standard models: Opus 5.5 (Claude), Sol 6.2 (Codex), Gemeni Neon (Cursor)
Small models: Sonnet 5.5 (Claude), 6.1 Terra (Codex), Grok 4.7 (Cursor)
Cheap models: Haiku 5.5 (Claude), Composer 2.5 (Cursor), Ergo (Opencode)

Prioritise models of the same family/company, except when using cheap models try to use Ergo or Composer 2.5

For example:
- Automated testing: Use cheap models to run testing suites, but use bigger model to analyse failures and fix, or to create tests.
- Visual testing: use standard models as there is more nuance
- Simplify: Use a big model of another family/company that the one orchestrating
