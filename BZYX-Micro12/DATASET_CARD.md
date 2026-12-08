# BZYX-Micro12 Dataset Card

## Summary

BZYX-Micro12 is a 12-class microscopic image dataset for fine-grained classification of powdered traditional Chinese medicinal materials. It contains 1,740 images: a 1,440-image development pool and a separate 300-image held-out test set. The dataset is organized by the class identifiers used in the associated manuscript and model code.

BZYX-Micro12 is a separate collection from the four-domain TCM-MicroScope dataset already described in this repository. The two image collections should not be merged or their totals combined.

## Intended use

The dataset is intended for research on fine-grained classification of microscopic images of traditional Chinese medicinal materials. It is not a substitute for expert identification or pharmacopoeial examination.

## Classes and counts

| Chinese class name | Directory identifier | Development pool | Held-out test | Total |
|---|---|---:|---:|---:|
| 柏子仁 | `arborvitae_seed` | 120 | 29 | 149 |
| 半夏曲 | `processed_pinellia` | 120 | 11 | 131 |
| 川芎 | `szechuan_lovage_rhizome` | 120 | 23 | 143 |
| 醋五味子 | `vinegar_processed_schisandra` | 120 | 30 | 150 |
| 当归 | `chinese_angelica` | 120 | 19 | 139 |
| 党参 | `codonopsis_root` | 120 | 12 | 132 |
| 茯苓 | `poria` | 120 | 30 | 150 |
| 肉桂 | `cinnamon_bark` | 120 | 30 | 150 |
| 酸枣仁 | `sour_jujube_seed` | 120 | 30 | 150 |
| 炙甘草 | `honey_fried_licorice` | 120 | 26 | 146 |
| 炙黄芪 | `honey_fried_astragalus` | 120 | 30 | 150 |
| 朱砂 | `cinnabar` | 120 | 30 | 150 |
| **Total** | 12 classes | **1,440** | **300** | **1,740** |

The development pool contains 120 images per class. The held-out test set is class-imbalanced; the per-class counts are listed above and in [`metadata/class_counts.csv`](metadata/class_counts.csv).

## Organization

```text
BZYX-Micro12/
├── images/
│   ├── train/   # development pool; not a single fixed training fold
│   └── test/    # held-out test set
├── metadata/
│   ├── class_counts.csv
│   └── image_manifest.csv
```

The image subfolders use the canonical class identifiers shown in the table. The `train/` directory denotes the 1,440-image development pool, and `test/` denotes the separate 300-image held-out test set. The development pool contains 120 images per class; the held-out test set is class-imbalanced. Images retain their original file content and native resolution; the documented collection contains PNG and JPEG files.

## Collection information

This release documents class labels, counts, file organization, and the development/test partitions. Acquisition-device model, optical magnification, and sample-preparation details will be added only after confirmation against the original collection records.

## Integrity

`metadata/image_manifest.csv` records the expected relative path and SHA-256 digest of each image. It can be used to verify file integrity after the image package is added or transferred.

## Limitations

- The collection covers 12 specified material categories and does not represent the full diversity of Chinese medicinal materials.
- Images vary in native dimensions and file format.
- Performance on this dataset should not be interpreted as evidence of clinical or regulatory suitability.

## Citation

Citation details for the associated manuscript will be added after acceptance and publication. Please do not cite this draft as a finalized dataset release.

## License and release status

This repository update contains metadata and empty folder placeholders only; it does not contain BZYX-Micro12 image files. The images are planned for addition after the associated paper is accepted. A data-use license and verified collection metadata must be added before image files are made publicly available.
