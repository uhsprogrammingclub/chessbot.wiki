# Chessbot Wiki

This is a place to lay out the roadmap, show the current status, and document the software.

Currently, we are working on improving the evaluation functions, increasing the efficiency of pruning, and enhancing debugging. 

---
### To Do:

* Create _original_ Piece-Square tables for all pieces (currently only has Knight table).
* Add pawn structure analysis
* Add king safety analysis (related to pawn structure)
* Encourage rooks to remain on open files or semi-open files

---
### Baselines

These are the baseline results (found from using the automated testing feature) to which you should be constantly comparing to. Any negative deviations from these baselines should be closely examined. We will indicate which of these should vary machine to machine.