# Eight queens by genetic search

Place eight queens on a chessboard so that no two attack each other. This experiment encodes a candidate as sixteen integers, one row and column pair per queen.

[GA.py](GA.py) selects parents in proportion to their scores, combines their genomes and mutates the offspring. [main.py](main.py) scores the boards and plots the minimum, mean, maximum and best score seen so far.

```sh
python -m pip install numpy matplotlib
python main.py
```

The run stops at a score of 8 or after 1,000 generations. Runs can follow different paths because the initial positions and reproduction are random.

**Reading the plot.** A score of 8 needs an independent board check. The evaluator collapses repeated positions into one occupied square and some attack scans skip the board boundary. Both can inflate the score. To verify a solution, check eight distinct rows, columns and diagonals in both directions.
