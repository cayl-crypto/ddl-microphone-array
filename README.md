# DDL Dataset — Microphone Array (MLSP 2025)

This repository documents the eight-channel microphone-array layout used with the **DDL Dataset for MLSP 2025**.

## Array layout

![Microphone array drawing with dimensions and sectors](microphone_array_physics.jpg)

The array is divided into four sectors. The top of the array is the `0°` reference; angles increase clockwise.

| Sector | Azimuth range | Channel labels |
|---|---|---|
| A | 315° to 45° | M0, M1 |
| B | 45° to 135° | M2, M3 |
| C | 135° to 225° | M4, M5 |
| D | 225° to 315° | M6, M7 |

## Recording channel order

| Dataset channel | Microphone |
|---|---|
| 1 | M1 |
| 2 | M0 |
| 3 | M3 |
| 4 | M2 |
| 5 | M5 |
| 6 | M4 |
| 7 | M7 |
| 8 | M6 |

Channel labels and sectors are shown below.

![Channel positions M0-M7 around the array](channels_in_microphone_array.jpeg)

For dataset recordings, use the recording-channel mapping above and treat the `0°` direction as the front reference. The physical layout and dimension drawing are shown for reference.

## Citation

If you use this dataset, please cite:

```bibtex
@inproceedings{safavi2025ddl,
  title={DDL: A Dataset for Drone Detection and Localization from Multi-Channel Audio and a Deep Uncertainty-Aware Framework},
  author={Safavi, Saeid and {\c{C}}ayli, {\"O}zkan and Safavi, Mohammad Amin and Cook, Ben and Wang, Wenwu},
  booktitle={2025 IEEE 35th International Workshop on Machine Learning for Signal Processing (MLSP)},
  pages={01--06},
  year={2025},
  organization={IEEE}
}
```
