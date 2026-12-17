# SE Lab 1: Development Environment Setup

## About Me
- **Name:** Isagani C. Rubio Jr.
- **Section:** BSCS - DS 6702
- **Goal for this course:** To build reliable, well-tested software using proper version control and industry-standard engineering workflows while learning how to effectively verify AI-assisted code.

## Project Idea
I would like to build a local-first web and voice ordering assistant for small food businesses and campus stalls. It would help small vendors take accurate orders faster, track inventory/receipts in SQLite, and reduce manual errors during peak hours.

## Setup
- `git --version`: git version 2.54.0.windows.1
- `python --version`: Python 3.12.5
- `code --version`: 1.146.0 69047191fc427f2f92828279aae1d90d8eeda7ab x64

## Reflection
1. **What did the AI get right, and what did it get wrong or leave out?**
   The AI correctly wrote the core formula to calculate the arithmetic mean (`sum(grades) / len(grades)`), which works for normal lists and single-item lists. However, it left out handling for an empty list, which raises a `ZeroDivisionError` instead of returning `0` as required by the lab specification.

2. **Why should you write tests before trusting AI-generated code?**
   AI-generated code often looks clean and works for the "happy path," which makes it easy to miss edge cases like empty inputs, invalid types, or unexpected values. Writing tests beforehand gives you an objective check against your actual requirements and catches silent bugs before they break your program.

3. **Why does it matter that your commits show your real name and email?**
   Git commit history serves as both proof of authorship and a clear audit trail for team collaboration. Linking commits to your real name and GitHub email ensures your contributions are properly credited on GitHub and makes it easy for teammates or instructors to know who made each change and why.  