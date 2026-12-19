# Immune Cell Image Classification (DATA3888, Group G17)

Deep-learning classification of cell images (B cells, CD4+ T cells, CD8+ T cells, macrophages) from a breast-cancer Xenium / H&E dataset, built for **DATA3888 Data Science Capstone**, University of Sydney, Semester 1, 2026.

> Private repository: team project.

## Structure

| Path | Contents |
|---|---|
| `notebooks/Project_Code_Setup.ipynb` | Main pipeline: 60/20/20 split, data augmentation, weighted random sampling for class imbalance, transfer learning with pretrained ResNet-50, EfficientNet-B0, DenseNet-121, MobileNetV3 and ViT-B/16, evaluation, Grad-CAM and SHAP |
| `notebooks/DATA3888 - Project.ipynb` | Exploratory data analysis |
| `notebooks/Data Augmentations.ipynb` | Augmentation experiments |
| `notebooks/Testing.ipynb` | Testing / evaluation runs |
| `data_prep/register_and_export_images.R` | Script that registers the H&E image and exports per-cell images |
| `sample_data/data_use/` | **5 example images per class only** |

## Data

The full dataset (~18 GB of cell images plus a 1.4 GB `.ome.tif` slide) is **not** in this repository. Only 5 sample images per class are included so the folder structure is visible. `notebooks/data_use` links to `sample_data/data_use`; to run on the full data, replace it with the full `data_use/` folder.

## Team

DATA3888 Group G17. The notebook labels each section with its author (e.g. data augmentation: James; split: Cindy; weighted sampling: Jack).

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/
```
