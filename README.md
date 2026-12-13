# Do Openings Win Games, or Do Players?

Testing two common chess beliefs with 7,461 evenly matched Lichess games.

## Question
Do some chess openings win more often than others, and does that change as players get better?

## Key findings
- **Myth 1, "Some openings just win more": It's complicated.** The most-played openings all landed within about 5 points of White's average win rate. The exception was the Van't Kruijs (1. e3), where White won 21 points less often.
- **Myth 2, "Openings matter more as you get better": It's complicated.** The gap between the best and worst opening was 11 points under 1500 and only 6 points at 1500–1899. At 1900+ it grew to about 20 points, but with only 32–180 games per opening, that's likely chance.

![Myth 1 chart](myth1_openings.png)

## Approach
1. **Data:** [Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess), 20,058 games.
2. **Cleaning (pandas):** kept rated games with 10+ turns and removed duplicates (15,064 games left), then grouped openings into families.
3. **Fair comparison:** kept only games where the two ratings were within 100 points (7,461 games), so stronger players don't skew the results.
4. **Analysis (SQL):** compared each opening's White win rate with White's overall average (49.1%), then repeated it at three rating levels, dropping groups under 30 games.

## Tools
Google Colab, Python (pandas, matplotlib), SQL (DuckDB)

## Limitations
- Shows a link, not cause and effect: players choose their openings.
- About 20,000 games from selected Lichess users, around 2017.
- Smaller groups, especially at 1900+, are less reliable.

## Files
- `Lichess_Openings_Analysis.ipynb`: full analysis
- `Chess Openings Project.pdf`: slide summary
- `myth1_openings.csv`, `myth2_rating_bands.csv`: result tables
## Next steps
Use a larger, more recent sample and compare fast games with slower games.
