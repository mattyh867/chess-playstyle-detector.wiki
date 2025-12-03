# Welcome to the Chess Playstyle Detector wiki!

This project aims to apply machine learning techniques to identify and classify distinct playing styles in chess from historical game data. The computer science problem is to develop an effective classification model that can recognise strategic and tactical patterns within a game of chess given the context of board. It must also be able to evaluate style consistency and variation between different styles within an individual player. My goal is for the model to be usable by the average player who wants to see their general playstyle; it would not be a tool for game analysis.

## Project Objectives
1. Develop and validate a dataset of labelled chess games from the Lichess database. The preprocessing pipeline should be documented, and labelling criteria should be made clear.

2. Create an initial classification model using Random Forest with chess-specific features (openings, game state, piece sacrifices, piece activity). A chess engine could also be used to help with certain features.

3. Design and train a neural network model for move sequence classification and compare its performance against the initial classification model using metrics such as accuracy, precision, and F1-score.

4. Evaluate the model by analysing misclassifications and testing it on games from high-level players outside of the dataset and then from players with a lower rating than those in the dataset.

5. Implement a system for users to use the model that features an accessible input/output UI.

