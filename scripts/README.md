# Scripts Directory

These Python scripts prepare [research data](../databases/README.md) for Hook Lens and Rough Guard. Several use paths relative to the working directory and move input files. Use copies of the source data.

## Hook Lens Scripts

The [image scripts](hook_lens_scripts/) work on folders of chess piece images.

- [`data_augmentation_script.py`](hook_lens_scripts/data_augmentation_script.py) rotates, flips and adjusts the brightness of images.
- [`image_resize_script.py`](hook_lens_scripts/image_resize_script.py) resizes images to 32×32 pixels.
- [`data_splitting_script.py`](hook_lens_scripts/data_splitting_script.py) and [`image_splitting_script.py`](hook_lens_scripts/image_splitting_script.py) move images from `data/` into training, test and validation folders.

## Rough Guard Scripts

The [game processing scripts](rough_guard_scripts/) extract behavioral features from chess games.

1. [PGN filtering](rough_guard_scripts/1.%20PGN%20Filtering/) filters games and counts accepted games by rating.
2. [Feature extraction](rough_guard_scripts/2.%20Feature%20Extraction%20%26%20DB%20Creation/) writes game features to SQLite and can move rejected files.
3. [Database labeling](rough_guard_scripts/3.%20Database%20Labeling/) applies player labels. The player lookup script reads a comma-separated list of Lichess tokens from `API_KEYS`.
4. [Player separation](rough_guard_scripts/4.%20Separate%20White%20%26%20Black/) splits each game's features by color.
5. [Distance computation](rough_guard_scripts/5.%20Compute%20Euclidean%20Distance/) compares the features with averages by rating group.
