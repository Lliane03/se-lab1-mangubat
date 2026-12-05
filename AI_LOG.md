# AI Usage Log
git add AI_LOG.md
## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function `average(grades)` that returns the average of a list of numbers.
- What it gave me: A function that returns `sum(grades) / len(grades)`.
- What was wrong or missing: Empty lists are not handled and cause a `ZeroDivisionError`.
- How I checked it: Ran it with `[80, 90, 100]` and `[2, 3]`; both returned the expected averages.
- What I changed: Added the `average` function to `grades.py`.