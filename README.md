# ManthanKhandelwal-byte-square-one
# Square One — Task 1: Chess Player Rating (Elo) Prediction

- **Name:** Manthan Khandelwal
- **Roll Number:** 260123041

## Overview
This repository contains my solution for **Task 1 (Chess Player Rating Prediction)** of the IITG.ai Square One recruitment challenge.

## Approach
- **Data Cleaning:**
  - Cleaned `?` characters from `white_elo` and `black_elo` and filtered out outliers (`< 100` or `> 3000`).
  - Standardized `result` (`1-0`, `0-1`, `1/2-1/2`) and filled missing results using checkmate (`#`) parity from `moves_uci`.
  - Recalculated `num_moves` from `moves_uci`, cleaned `time_control` values, filled remaining missing categoricals with `"unknown"`, and deduplicated by `game_id`.
- **Feature Engineering:**
  - Extracted move and turn counts (`half_move_count`, `w_turn_count`, `b_turn_count`).
  - Counted checks, captures, castling, promotions, and piece move counts (`N`, `B`, `R`, `Q`, `K`) for both White and Black.
  - Added individual first 10 moves (`ply_1`–`ply_10`), per-player 5-move opening sequences (`w_start_5`, `b_start_5`), and combined opening sequences (`start_seq_4`, `start_seq_6`, `start_seq_8`, `start_seq_12`).
- **Modeling:**
  - Started with a `RandomForestRegressor` baseline on `num_moves` (White MAE: `245.32`), then added engineered move/piece counts.
  - Switched to separate `CatBoostRegressor` models (MAE loss, `depth=8`, `learning_rate=0.05`) for White and Black Elo using both numerical and categorical opening/metadata features.
  - Trained final models on 100% of `train.csv` (1,500 iterations each) and clipped test predictions to `[800, 1800]`.
