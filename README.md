# Rough Hook

<div align="center">
  <img src="assets/RH.png" width="200px" alt="Rough Hook Logo">
</div>

## Overview

Rough Hook is a completed university team project. We studied whether Kolmogorov-Arnold networks (KANs) could improve chess position evaluation, piece recognition and the detection of unusual play.

The [Rusty Brain engine](rusty_brain/src) runs on a CPU with the [included neural network weights](nnue_models/simple_with_more_data-40/quantised.bin). You can [try a position](#usage-examples) or jump to the [research results](#research-results).

## Installation

With stable Rust and Cargo on a 64-bit system, run these commands from the repository root. They build Rusty Brain and run six [move generation tests](rusty_brain/src/tests.rs), one per piece type. No GPU, Python, Qt or separate dataset is required.

```sh
cargo build --locked --release -p rusty_brain
cargo test --locked --release -p rusty_brain --lib -- --skip perft
```

For the full engine suite, run `cargo test --locked --release -p rusty_brain`. The [perft tests](rusty_brain/src/perft.rs) count legal move sequences at increasing depths. The largest case checks over eight billion sequences.

## Research Objectives

- Can KANs replace traditional evaluation functions in chess engines?
- Do KANs offer advantages in computer vision tasks when computational overhead is justified?
- How do KANs perform in behavioral pattern recognition compared to multilayer perceptrons (MLPs)?

## Project Architecture

The [Cargo workspace](Cargo.toml) contains three research components and two programs that connect them to the modified [Cute Chess](cutechess/) GUI.

| Rust package | Role |
| --- | --- |
| [`rusty_brain`](rusty_brain/src/lib.rs) | Generates legal moves, searches positions and evaluates them with an efficiently updatable neural network (NNUE). |
| [`hook_lens`](hook_lens/src/main.rs) | Converts a board image into the piece placement field of Forsyth-Edwards Notation (FEN). |
| [`hook_lens_integration`](hook_lens_integration/src/main.rs) | Passes that placement to Rusty Brain and finds a move assuming White to play. |
| [`rough_guard`](rough_guard/src/main.rs) | Trains a classifier on features extracted from chess games. |
| [`rough_guard_integration`](rough_guard_integration/src/main.rs) | Processes a folder of game records with Python and reports one pair of predictions for White and Black. |

## Project Components

### Rusty Brain - Chess Engine

Rusty Brain accepts a subset of the [Universal Chess Interface (UCI)](rusty_brain/src/uci.rs) commands.

- [Bitboards](rusty_brain/src/bitboards.rs) represent sets of squares. [Magic bitboards](rusty_brain/src/magic.rs) look up sliding piece attacks.
- [Board state](rusty_brain/src/board.rs) tracks moves and updates the neural network inputs as pieces move.
- The active [alpha-beta search](rusty_brain/src/alphabeta.rs) uses a fixed depth and the [NNUE evaluator](rusty_brain/src/nnue.rs). We trained the network with [Bullet](https://github.com/jw1912/bullet).
- The [hand-crafted evaluator](rusty_brain/src/evaluation.rs) is also available for study.

### Hook Lens - Computer Vision

Hook Lens uses OpenCV to [extract board squares](hook_lens/src/input_data_handling/board_square_extracting.rs). The experiment compared convolutional neural networks (CNNs) with MLP and KAN classifiers.

- [CNN and KAN model architectures](hook_lens/src/data_and_model/model.rs) and [training pipeline](hook_lens/src/data_and_model/training.rs)
- Chess piece classification across 13 classes (6 white, 6 black, empty)
- [Piece placement generation](hook_lens/src/input_data_handling/fen_string_generation.rs) from the 64 predictions

### Rough Guard - Behavioral Analysis

Rough Guard compared [MLP and KAN classifiers](rough_guard/src/model.rs) for potential cheating detection. The [training pipeline](rough_guard/src/training.rs) uses class weights to account for imbalanced labels. The [input features](rough_guard/src/data.rs) include time usage and move accuracy.

### Cutechess Integration

The modified C++/Qt GUI launches [HookLens](cutechess/projects/gui/src/hooklenswindow.cpp) and [RoughGuard](cutechess/projects/gui/src/roughguardwindow.cpp) from the **Tools** menu. For a [source build](cutechess/README.md#building-from-source), use a fresh build directory. The checked-in `cutechess/build/` contains generated files from the original machine.

## Databases

The repository omits the training datasets and model weights for Hook Lens and Rough Guard. Check the [data, model and system requirements](databases/README.md) before running either experiment. Training clears its output directory, and the Rough Guard integration removes database files on startup.

## Scripts

The [Python scripts](scripts/README.md) prepare training images and extract game features from Portable Game Notation (PGN) files.

## Usage Examples

Start the engine with `cargo run --locked --release -p rusty_brain`. Enter these commands to ask for a move after 1. e4 e5.

```text
uci
isready
position startpos moves e2e4 e7e5
go depth 3
quit
```

Look for `uciok`, `readyok` and a `bestmove` response.

## Research Results

These are the team's findings from the original experiments.

### Chess Engine Evaluation

The team reported an NNUE rating of 2400-2600 Elo. The repository does not include the rating protocol. CUDA optimization constraints prevented us from integrating a KAN evaluator into real-time play.

### Computer Vision Classification

CNN+KAN reached 97.86% accuracy compared with 96.05% for CNN+MLP, a gain of 1.81 percentage points. Inference time increased by 14.3%, from 28.82 ms to 32.93 ms. Hyperparameter tuning helped more than increasing the number of node parameters.

### Behavioral Anomaly Detection

Both KAN and MLP performed at chance level. The team identified the choice of behavioral features as a likely limitation.

## License

Rough Hook uses the [MIT License](LICENSE). [Cute Chess has its own licensing terms](cutechess/README.md#license).
