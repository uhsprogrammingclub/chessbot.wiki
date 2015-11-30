# Chessbot Wiki

This is a place to lay out the roadmap, show the current status, and document the software.

Currently, we are working on improving the evaluation functions, increasing the efficiency of pruning, and enhancing debugging. 

---
### To Do:

* Fix the SAN print out so it accounts for multiple pieces being able to move to the same spot
* Create _original_ Piece-Square tables for all pieces (currently only has Knight table).
* Improve pawn structure analysis, test current algorithms 
* Add king safety analysis (related to pawn structure)
* Encourage rooks to remain on open files or semi-open files
* Employ Static Exchange Evaluations in move reordering
* Increase efficiency of EPD function
* Engine Testing with EPD implementation
    * Bratko-Kopec Test, Silent But Deadly Test, Louguet Chess Test II, One Hour Test 
* Improve Nodes Per Second - needs to find a way to increase speed
* Add end game tables 
* Late move reductions for increased search performance as seen [here](https://chessprogramming.wikispaces.com/Late+Move+Reductions)
* Proper tournament testing
* Improved time management analysis with proper extensions and support of all times

---
### Errors

* Issues with repetition
* End-game does not come to a conclusion because sides do not know how to finish (50-move rule might help this)

---
### Baselines

These are the baseline results (found from using the automated testing feature) to which you should be constantly comparing to. Any negative deviations from these baselines should be closely examined. We will indicate which of these should vary machine to machine.

- Bratko Kopec test positions: 
    * Without pawn structure evaluations: 8/24 with 5 seconds per move; 9/24 with 1 minute per move
    * With pawn structure evaluations: 9/24 with 10 seconds per move; 11/24 with 1 minutes per move

- Win At Chess Suite: Time Allowed: 5000 Number Correct: 159/300

- Perft 10 Tests:
    * Perft test finished successfully in 114.4567 mins (Without bitboards)
    * Perft test finished successfully in 93.786 mins (With bitboards)