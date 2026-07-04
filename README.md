# JPEG Compression Project

This repository contains a student implementation of JPEG compression using Python and Jupyter Notebook.

## Project overview
- Implements JPEG pipeline concepts: RGB → YCbCr conversion, chroma subsampling, block processing, DCT-based frequency analysis, quantization, and reconstruction.
- Includes explanatory markdown sections, image examples, and code scaffolding for a learning project.
- The main notebook is `4011262043-faezeBagherian (1).ipynb`, with supporting assets in `assets/`, documentation in `docs/`, and sample images in `images/`.

## Repository contents
- `4011262043-faezeBagherian (1).ipynb` – main notebook with the compression implementation, analysis, and visual examples.
- `requirements.txt` – Python dependencies for running the notebook.
- `assets/` – diagrams and visual aids used in the notebook.
- `docs/` – supplementary documentation.
- `images/` – image files used for compression experiments.

## Setup
1. Create a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Start Jupyter Notebook:
   ```powershell
   jupyter notebook
   ```

## Notes
- The notebook currently uses `numpy`, `matplotlib`, `imageio`, and `ipykernel`.
- If you add more code, keep the implementation aligned with the course requirements.
