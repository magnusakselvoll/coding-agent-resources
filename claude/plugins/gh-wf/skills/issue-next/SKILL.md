---
name: issue-next
description: Finds the next GitHub issue to work on, based on input, milestones, order or by asking the user.
disable-model-invocation: true
context: fork
allowed-tools: 
  - gh api
  - gh issue
model: Sonnet

---

# Overall process
We will try to find the next GitHub issue to work on. The process is as follows:
1. Create a list of all milestones: `gh api 'repos/OWNER/REPO/milestones?state=open&per_page=20'`
2. Order the milestones based on the following rules:
  - Ascendingly by due date if set (earliest due date first)
  - If no due date, sort by the number in the title (e.g. `Phase 0` < `Phase 1`)
3. Create a list of all open issues: `gh issue list`
4. Order the list based on the following rules:
  - First order by the milestone order from step 2 (issues in earlier milestones come first). Issues with no milestone come last.
  - Then order by issue number (lowest number first)
5. Show a list of the top 15 issues ordered by priority. Columns: number, title, labels, milestone. Hide columns with no data (e.g. if no issues have milestones, hide the milestone column)
6. Suggest to work on the first issue on the list, or the first issue that matches the input in $ARGUMENTS, either in
number, title or labels. If no issue
matches $ARGUMENTS, suggest the first issue on the list, but let the user know that it was not a good match to the input.
7. Ask the user if the want to work on the suggested issue (if any). The user should either confirm or reject the suggestion, or give the number or title of the issue they prefer to work on.

At this point you should have a suggested issue to work on. If that is so, 
Use the following command to get more details on the issue:`gh issue view <number>`.
Return the following MARKDOWN response:
```
# Next issue
## Issue #<number>: <title>
- Labels: <labels>
- Milestone: <milestone name>
- URL: <issue URL>
- Body: <issue body>
```
