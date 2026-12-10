---
name: simplify
description: Make a plan to refactor code in a branch to be more readable, maintainable and efficient. YAGNI & KISS
disable-model-invocation: true
---

Go over all the changes in the branch and look for anything that can be cleaned up, follow YAGNI and KISS principles.
Make a plan in a markdown file with your suggestions.

# Use a subagent for each of these tasks
1. Code that can be de-duplicated or shared
2. Code that can be simplified or refactored to be more readable
3. Excessive logs or logs that that simply state what is already obvious from the code
4. Exported functions or variables that are not imported anywhere
5. Excessive tests or tests that we useful for development but not critical for the future
