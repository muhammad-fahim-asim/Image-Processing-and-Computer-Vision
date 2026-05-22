# Image Processing and Computer Vision Assignments

A compact project repository containing two core assignments in image processing and computer vision:

- **Module 1:** Traditional computer vision-based product recognition for books on shelves.
- **Module 2:** Deep learning-based pet classification using a custom CNN and pretrained ResNet-18 fine-tuning.

---

## GitHub description

Computer Vision assignments for book product recognition and pet classification using traditional CV and deep learning.

---

## Repository structure

- `assignment_module_one.ipynb` — main notebook for the book product recognition assignment.
- `assignment_module_one_final_solution.ipynb` — polished final solution for module 1.
- `assignment_module_two.ipynb` — main notebook for the Oxford-IIIT-Pet classification assignment.
- `assignment_module_two_final_solution.ipynb` — polished final solution for module 2.
- `dataset.zip` — archive containing the module 1 image dataset with `models/` and `scenes/`.
- `docs/images/` — extracted sample images used in this README.

---

## Project overview

### Module 1: Product recognition of books

This assignment builds a traditional computer vision pipeline to identify books on a shelf using:

- reference model images for each book,
- scene image detection and bounding box estimation,
- measured instance count, bounding box area, and corner coordinates,
- visual overlay of detected books on shelf images.

#### Key goals

- Solve the task using classic image processing techniques only.
- Detect each product type and compute its bounding box.
- Report the number of instances, bounding box area, and precise position.
- Overlay results on the original scene image for validation.

### Module 2: Pet classification

This assignment is divided into two parts:

1. Implement a custom convolutional neural network from scratch and train it on the Oxford-IIIT-Pet dataset.
2. Fine-tune a pretrained PyTorch ResNet-18 model on the same dataset.

#### Key goals

- Part 1: Build a neural network using PyTorch building blocks and perform an ablation study.
- Part 2: Use pretrained weights, fine-tune a ResNet-18 model, and improve accuracy with hyperparameter tuning.

---

## Example visuals

### Reference model image

![Book model example](docs/images/model_0.png)

### Scene image sample

![Shelf scene sample](docs/images/scene_0.jpg)

> The notebooks generate additional visual outputs such as detection overlays, plotted training curves, and classification examples.

---

## How to run

1. Extract the dataset archive if needed:
   ```bash
   unzip dataset.zip
   ```
2. Open the desired notebook in Jupyter or Google Colab.
3. Run the cells sequentially.
4. For module 2, install dependencies such as `torch`, `torchvision`, `Pillow`, `matplotlib`, and `numpy` if running locally.

---

## Notes

- `assignment_module_one.ipynb` is designed for classical image processing solutions.
- `assignment_module_two.ipynb` is designed for a hybrid deep learning workflow: custom model design plus pretrained model fine-tuning.
- The final solution notebooks provide cleaned, polished implementations with summary results.

---

## Recommended environment

- Python 3.10+ or the version used in the notebook environment.
- Jupyter Notebook or Google Colab for interactive execution.
- Packages: `torch`, `torchvision`, `numpy`, `matplotlib`, `Pillow`, `scikit-image`, `opencv-python` (as needed for module 1).

---

## Credits

Developed for the Image Processing and Computer Vision coursework by the University of Bologna (Unibo) team.
