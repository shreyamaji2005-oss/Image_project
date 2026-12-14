# Handwritten Digit and Character Recognition System

This repository contains the Jupyter notebook for the handwritten character recognition project.

## Project workflow
1. Load EMNIST ByClass training labels.
2. Generate synthetic character images for a demonstration.
3. Create a noisy scanned-line image.
4. Apply Gaussian blur and Otsu thresholding.
5. Segment character regions using contours.
6. Train a CNN and predict segmented characters.

## Important note about the current notebook
The notebook currently reads the EMNIST **label** file, but it does not load the original EMNIST image file. Instead, it creates synthetic OpenCV text images and pairs them with the labels. Therefore, the current model is a demonstration pipeline, not a model trained on genuine handwritten EMNIST images. Also, the character-to-label mapping should be checked against the official EMNIST ByClass mapping before reporting recognition accuracy.

Some cells use Google Colab-specific paths (`/content`) and `google.colab.output`. Those cells will need local-path adjustments or should be skipped when running in VS Code. The final cell(s) also repeat earlier inference/output work.

## Requirements
- Python 3.10 or 3.11 recommended
- See `requirements.txt`

## Run in VS Code
1. Install Python and the VS Code Python extension.
2. Extract this project folder.
3. Open the folder in VS Code (`File > Open Folder`).
4. Create and activate a virtual environment:

   **Windows PowerShell**
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install dependencies:
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
6. Open `Image_project.ipynb`, select the `.venv` Python kernel, and run the notebook from the top.

## Dataset
Place the required EMNIST ByClass label gzip file in a local `data/` folder:

`data/emnist-byclass-train-labels-idx1-ubyte.gz`

The notebook's original `/content/...` path must be changed to this local path before running the first cell outside Colab. Do not upload dataset files or trained model weights to GitHub unless you have checked their size and redistribution terms.

## GitHub
1. Create a new empty repository on GitHub.
2. In this folder, open a terminal and run:
   ```bash
   git init
   git add .
   git commit -m "Initial project setup"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```
3. Replace the remote URL with your own GitHub repository URL.

## Suggested next improvements
- Load the actual EMNIST image and label files together.
- Use the official EMNIST ByClass class mapping.
- Replace hard-coded Colab paths with paths based on the project directory.
- Remove Colab-only output/server cells.
- Keep one inference cell and save the trained model under an ignored `models/` directory.
