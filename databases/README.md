# Research data and models

Rusty Brain embeds the [NNUE weights](../nnue_models/simple_with_more_data-40/quantised.bin) at compile time. Its move generation tests need no external data.

The training datasets and trained weights for Hook Lens and Rough Guard are absent from this checkout. Both projects use system OpenBLAS and target CUDA for inference. Hook Lens also uses OpenCV.

## Hook Lens

The [image loader](../hook_lens/src/data_and_model/data.rs) reads labeled 32×32 color images from two SQLite files under `hook_lens/data_in_sql_lite/`.

- `chess_pieces_images_old_train_augmented.db` supplies the `train` table.
- `chess_pieces_images_old_test.db` supplies the `test` table.

[Board recognition](../hook_lens/src/main.rs) takes an image path and expects CNN weights under `hook_lens/hook_lens_models/cnn_models/cnn_hook_lens/`. [Image preprocessing](../hook_lens/src/input_data_handling/board_square_extracting.rs) also uses hard-coded paths for an RGBA template (`input_img.png`) and intermediate images.

## Rough Guard

The [data loader](../rough_guard/src/data.rs) reads the `distances` table in `merged_unnorm.db` and splits each class into training and test sets. The database path and [training output path](../rough_guard/src/main.rs) are specific to the original machine.

The [GUI integration](../rough_guard_integration/src/main.rs) processes a folder of PGN games with [Python scripts](../scripts/README.md) and expects MLP weights under `rough_guard/rough_guard_models/mlp_model/model/`. The [sample games and databases](../rough_guard_integration/) illustrate the integration. The training database is separate.

## Files replaced during experiments

[Hook Lens](../hook_lens/src/data_and_model/training.rs) and [Rough Guard](../rough_guard/src/training.rs) delete and recreate their output directories before training. The Rough Guard integration attempts to delete **every `.db` file** in `../rough_guard_integration/` before checking its arguments.
