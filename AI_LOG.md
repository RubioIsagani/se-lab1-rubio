# AI Usage Log

## Entry 1 — Week 1 Lab
- **Tool:** GitHub Copilot Chat
- **What I asked:** "Write a Python function average(grades) that returns the average of a list of numbers."
- **What it gave me:** A basic function returning `sum(grades) / len(grades)` without checking whether `grades` was empty.
- **What was wrong or missing:** It raised a `ZeroDivisionError` when passed an empty list `[]`, violating the lab rule that an empty list must return `0`.
- **How I checked it:** Wrote unit tests in `test_grades.py` (normal list, single grade, empty list, floats, and negative/zero values) and ran them with `python -m pytest`.
- **What I changed:** Added an `if not grades: return 0` guard clause at the top of `average(grades)` and re-ran `pytest` until all tests passed.