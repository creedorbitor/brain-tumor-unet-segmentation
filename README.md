# Brain Tumor Segmentation with U-Net

U-Net trained from scratch for binary brain-tumor segmentation on the
[Kaggle Brain Tumor Segmentation dataset](https://www.kaggle.com/datasets/nikhilroxtomar/brain-tumor-segmentation)
(3,064 MRI/mask pairs).

## Contents

- `brain_tumor_unet_segmentation.ipynb` — fully executed Kaggle notebook with outputs.

The notebook covers:

1. Loading the dataset from Kaggle (current `/kaggle/input/datasets/...` layout).
2. Preprocessing: resize to 256×256, normalize, binarize masks, augmentation.
3. `tf.data` dataset and dataloader with shuffling, batching and prefetching.
4. IoU definition, plus why IoU is preferred over pixel accuracy for segmentation.
5. Training parameters, training curves and IoU results.
6. Test samples showing input, expected mask, prediction and overlay.

## Results

| Metric | Value |
|---|---|
| Best validation IoU | 0.6986 |
| Test IoU | 0.6905 |
| Test Dice | 0.8105 |
| Test pixel accuracy | 0.9933 |

Pixel accuracy is included to show why it is misleading here: tumor pixels are only
about 1–2% of each image, so a background-only prediction still scores very high.

## Running on Kaggle

1. Open the notebook on Kaggle.
2. Add the dataset `nikhilroxtomar/brain-tumor-segmentation` via **Add Input**.
3. Enable a GPU accelerator and run all cells.

The notebook was executed on Kaggle with a T4 GPU.
