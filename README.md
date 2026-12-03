# Sportsbook Simulator

A retro-style sportsbook game built in Python for BTE320 (Programming in Python), University of Miami.

The program creates a league of made-up teams and players, sets its own betting lines by simulating every game 1,000 times, takes bets with fake money, plays the games, pays out winners, and ends with a Pandas report with charts.

[Open in Colab](https://colab.research.google.com/github/faa2233/Bet-Tracker/blob/main/sportsbook_simulator.ipynb)

## How to run
1. Open `sportsbook_simulator.ipynb` in Google Colab (link above).
2. Click **Runtime → Run all**.
3. Scroll to the bottom, type your name, and play using the menu.

## Features
- 8 made-up teams with randomly generated players
- A featured 8:00 PM prime-time game every day, plus quick games on demand
- Bet types: moneyline, spread, over/under, player points props, alternate lines, and parlays
- Lines priced by simulating each game 1,000 times, with a house margin (vig)
- $1,000 fake bankroll with input checks (you can't bet more than you have)
- Retro scoreboards, standings, and a full betting report with charts

## How the sportsbook sets its lines
1. Simulate the game 1,000 times.
2. Count how often each bet would have won.
3. Turn that chance into odds and add the house's cut (a 50/50 bet is posted at -110).
4. Spreads, totals and props use the half-point line that splits the 1,000 games closest to 50/50, so bets can't tie.

## Course concepts used
| Concept | Where |
|---|---|
| Functions | Odds conversions, payouts, pricing |
| Recursion | Parlay odds (`parlay_decimal`) |
| Tuples, lists, dicts, sets | Scores, game boards, teams, used names, teams playing today |
| Exceptions | `raise ValueError` for bad odds or stakes; `try/except` for menu input |
| Classes and encapsulation | `Team`, `Game`, `Bet`, and the private bankroll in `Bettor` |
| Inheritance and polymorphism | `Parlay(Bet)`, and the abstract `Sport` class with `Basketball` |
| Pandas | Betting report: summary statistics, correlation, results by bet type and day |
| Matplotlib | Odds vs. profit scatterplot, boxplots, bankroll over time |

## Built with
Python, Pandas and Matplotlib in Google Colab. No external APIs, web frameworks or machine learning.

## Author
Frank Andriani
