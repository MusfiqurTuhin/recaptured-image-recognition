# Recaptured Image Recognition

Code for **Deep Learning-Based Recognition of Recaptured Images for Digital Media Authentication**, published at the 28th International Conference on Computer and Information Technology (ICCIT 2025), Cox's Bazar, 19 to 21 December 2025.

Paper: [IEEE Xplore](https://ieeexplore.ieee.org/document/11491836)

The study introduces a public dataset of 1,088 images (544 originals captured on smartphones and 544 recaptures photographed from a PC screen) and compares three pretrained CNNs on two inputs, raw RGB images and Canny edge maps.

## Results

Test accuracy from the paper.

| Input | InceptionV3 | DenseNet201 | Xception |
| :-- | :-: | :-: | :-: |
| RGB | 97.20% | 99.12% | 94.06% |
| Canny edges | 98.82% | 98.31% | 99.01% |

## Contents

| Folder | Purpose |
| :-- | :-- |
| `code_RGB/` | Training and evaluation notebooks for the RGB images, one per model |
| `code_canny/` | The same notebooks for the Canny edge images |

The notebooks were written for Google Colab and expect the dataset folders `original` and `recapture` (and their Canny counterparts) at the paths set in the first cells.

## Dataset

The dataset is not stored in this repository because of its size. It is available from the original release:

- [Google Drive folder](https://drive.google.com/drive/folders/1yS5EGEMTEV4ip1nyvYB2H2Y7JTNOpa_c)

Kaggle and Hugging Face copies are planned. This section will link to them when they are published.

## Authors

Jahidul Islam, Md. Mahbubur Rahman Tusher, Md. Musfiqur Rahman, Sadia Afrin Mou and Soumitro Sarkar.

The first release of this code is at [iamthejahid/recaptured-image-recognition](https://github.com/iamthejahid/recaptured-image-recognition).

## Citation

```bibtex
@inproceedings{islam2025recaptured,
  title     = {Deep Learning-Based Recognition of Recaptured Images for Digital Media Authentication},
  author    = {Islam, Jahidul and Tusher, Md Mahbubur Rahman and Rahman, Md. Musfiqur and Mou, Sadia Afrin and Sarkar, Soumitro},
  booktitle = {2025 28th International Conference on Computer and Information Technology (ICCIT)},
  year      = {2025}
}
```

## Licence

Code is released under the MIT licence. See `LICENSE`.
