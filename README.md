# Canvas Grade Planner

A grade planner built in Python for BTE320 (Programming in Python), University of Miami.

It knows every graded item and its weight from my class syllabi, pulls due dates from my Canvas calendar, and tells me what I need on everything left to finish with an A.

[Open in Colab](https://colab.research.google.com/github/faa2233/Bet-Tracker/blob/main/canvas_grade_planner.ipynb)

## How to run
1. Open `canvas_grade_planner.ipynb` in Google Colab (link above).
2. Click **Runtime → Run all**.
3. Use the menu at the bottom by typing a number.

## Menu
1. **Import Canvas calendar**: upload the `.ics` file from Canvas (Calendar → Calendar Feed) to fill in real due dates
2. **Enter scores**: enter as many scores as you want (`88` or `18/20`), then see your current grade and what you need for an A
3. **What do I need for an A?**: current grade and the average needed on everything not graded yet
4. **What's due this week**: ungraded items due in the next 7 days
0. **Quit**

## How "what do I need" works
**needed = (93 − points earned so far) ÷ % of the grade still left × 100**

Example: 63 points earned with 30% of the grade left → (93 − 63) ÷ 30 × 100 = **100%** needed.

## Classes tracked
| Class | Graded items |
|---|---|
| BTE320 – Programming in Python | Midterm, Final, Homework, Data Analysis, Capstone project, Project evaluations |
| BUS300 – Critical Thinking & Persuasion | 4 writing assignments, 5 oral presentations, Journal, Final, Participation |
| BSL476 – The Law of Risk | Written midterm, Oral midterm, Group project, Participation, Final |

## Course concepts used
| Concept | Where |
|---|---|
| Strings | Reading the Canvas `.ics` file (`startswith`, `split`, `replace`) |
| Branching and loops | Menu, reading the calendar, entering scores |
| Tuples, lists, dictionaries | `MY_CLASSES`, the `courses` dictionary |
| Functions | One function per menu option, `read_score`, `show_summary` |
| Exceptions | `try/except` in `read_score` so typos don't crash the app |
| Classes | `CalendarItem`, `GradedItem`, `Course` |
| Inheritance and polymorphism | `GradedItem(CalendarItem)`; both have their own `describe()` |
| Pandas | `Course.table()` builds a DataFrame of items, weights, due dates and scores |

## Built with
Python and Pandas in Google Colab. No external APIs, web frameworks or machine learning. Canvas data comes from the calendar file Canvas lets students download.

## Author
Frank Andriani
