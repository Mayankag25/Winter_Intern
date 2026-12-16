# Crack Detection

Image-based crack detection for material, e.g. LPBF Al6061 with 1 wt% TiB2> optical micrographs. This folder holds the raw slides, resized images, labelled masks, preprocessing code and outputs.

## Folder structure

| Folder | Contents |
|---|---|
| `slide_images/` | Original images extracted from the slides (.tiff), numbered 1 to 127 |
| `images_resized/` | Images resized to <2336 x 1750> for model input (.tiff) |
| `label_mask/` | Ground-truth crack masks (.png), one per image with the same number |
| `Img_Modify Code/` | Contain python script for converting slides to images, resizing and checking image size |
| `Output/` | Crack labels as `Label_cracks.xlsx` and `Labelcracks.csv` |
| `Parameter/` | <describe, e.g. processing or training parameters> |

## Workflow

1. Extract images from the presentation slides (`ppt_to_img.ipynb`).
2. Check and change image sizes (`size_checker&changer.ipynb`).
3. Resize to a common size (`resize_img.ipynb`) and save to `images_resized/`.
4. Label cracks and save masks to `label_mask/`.
5. Export labels to `Output/`.

## Data details

- Number of images: 127
- Image format: TIFF (images), PNG (masks)
- Image size after resizing: <e.g. 2336 x 1750>
- Mask values: < 0 = background, 255 = crack>
- Naming: image `n.tiff` pairs with mask `n.png`

## Requirements

- Python 3
- <opencv-python, numpy, pandas, jupyter>

## Author

Mayank, under the guidance of Dr. Sumanth Nani Enugala
