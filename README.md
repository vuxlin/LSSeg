# LSSeg

**An Efficient Hierarchical Network for Segmentation of Linear Structures in Biomedical Images**

LSSeg is an ultra-lightweight hierarchical network for segmenting line-like
structures in biomedical images, including retinal vessels, muscle aponeuroses,
and microtubules. With approximately 28K parameters and 2.1 GFLOPs, it combines
hierarchical feature perception with locally aware reconstruction to produce
accurate and continuous segmentation masks without complex post-processing.

## Highlights

- Ultra-lightweight architecture with approximately 28K parameters.
- Feature Decimation Modules (FDMs) for hierarchical line-feature extraction.
- Reconstruction Modules (RMs) with Focus Locally (FoL) blocks for local detail recovery.
- Gated Skip Connections (GSCs) for adaptive feature fusion.
- Five-fold cross-validation workflow and pretrained checkpoints for three biomedical datasets.

## Results

<p align="center">
  <img src="figures/Results.png" width="80%" alt="Qualitative segmentation results on three biomedical image datasets">
</p>

<p align="center">
  Qualitative comparisons on muscle aponeurosis, retinal vessel, and microtubule datasets.
  LSSeg produces precise, locally continuous, and noise-robust segmentation masks.
</p>

## Architecture

<p align="center">
  <img src="figures/Framework.png" width="80%" alt="LSSeg network architecture">
</p>

<p align="center">
  Overview of (a) LSSeg, (b) the Feature Decimation Module, and
  (c) the Reconstruction Module.
</p>

LSSeg follows an encoder-decoder design. FDMs hierarchically extract features,
RMs progressively reconstruct the segmentation, and GSCs improve information
flow between corresponding stages.

## Repository Structure

```text
LSSeg/
|-- ablation.py          # Ablation study entry point
|-- config.yaml          # Training configuration
|-- data/
|   `-- data_sample/     # Sample images and reference outputs
|-- dataset.py           # Dataset and data-loader definitions
|-- eval.py              # Evaluation entry point and metrics
|-- figures/             # README figures
|-- log/                 # Pretrained checkpoints and experiment outputs
|-- loss.py              # Loss functions
|-- models/
|   |-- ab.py            # Ablation model variants
|   |-- layers.py        # Core network layers
|   |-- lsseg.py         # LSSeg model definition
|   |-- rfa_conv.py      # Receptive-field attention convolution
|   `-- ska.py           # Selective kernel attention
|-- predict.py           # Inference example
|-- requirements.txt     # Python dependencies
|-- train.py             # Five-fold training entry point
`-- utils.py             # Shared utilities
```

## Installation

Clone the repository and install the dependencies in a virtual environment:

```bash
git clone https://github.com/BM-AI-Lab/LSSeg.git
cd LSSeg

python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

A CUDA-enabled PyTorch installation is recommended for training and is required
by the default ablation and evaluation entry points.

## Data Preparation

Organize a dataset as follows:

```text
data/
`-- your_dataset/
    |-- images/
    |-- labels/
    `-- pairs.csv
```

`pairs.csv` must contain image and label paths in two headerless columns:

```csv
data/your_dataset/images/img01.png,data/your_dataset/labels/img01.png
data/your_dataset/images/img02.png,data/your_dataset/labels/img02.png
```

Paths are resolved from the repository root. Sample inputs, ground-truth masks,
and predictions are available under `data/data_sample/` for tubulin, muscle,
and vessel images.

## Training

Set the experiment options in `config.yaml`:

```yaml
batch_size: 8
data_pair_file: data/tubulin/pairs.csv
drop_last: true
image_mode: L
in_channels: [1, 8, 8]
lr: 0.01
lr_decay_epoch: 10
num_epochs: 100
resize: [512, 512]
weight_decay: 0.00012
```

Use `image_mode: L` with `in_channels: [1, 8, 8]` for grayscale images. For
RGB images, set `image_mode: RGB` and make the first value of `in_channels`
equal to `3`.

Start five-fold cross-validation:

```bash
python train.py
```

When prompted with `log :`, enter an experiment name. Checkpoints, plots,
per-fold metrics, and the aggregated metrics file are written to
`log/<experiment-name>/`.

## Inference

Pretrained checkpoints for the three supported image types are included in:

- `log/LSSeg188_tubulin/`
- `log/LSSeg188_muscle/`
- `log/LSSeg388_vessels/`

The example in `predict.py` uses the tubulin checkpoint and sample images by
default:

```bash
python predict.py
```

To run inference on other images, edit the checkpoint path, input folder,
image mode, model channels, device, and output folder in the script's
`if __name__ == '__main__':` block. Use mode `L` for grayscale images and
`RGB` for color images.

## Evaluation

Set `model_path` in the `if __name__ == '__main__':` block of `eval.py`, then run:

```bash
python eval.py
```

The evaluator reads the saved experiment configuration, evaluates the dataset
listed in `data_pair_file`, and writes `metrics.csv` next to the checkpoint. It
reports ODS, OIS, Dice, IoU, MSE, MAE, PSNR, FLOPs, and parameter count. The
default entry point uses CUDA; change the device in `eval.py` to evaluate on CPU.

## Ablation Studies

Run all model variants with:

```bash
python ablation.py
```

The ablation entry point uses CUDA and stores results under `log/ab/`.

## Citation

If you use LSSeg in your research, please cite:

```bibtex
@inproceedings{yu2025efficient,
  title={An Efficient Hierarchical Network for Segmentation of Linear Structures in Biomedical Images},
  author={Yu, Xinglin and Shi, Xiutao and Chen, Xiao and Li, Xuan and Zhang, Guangdian and Zhao, Aite},
  booktitle={2025 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  pages={4355--4358},
  year={2025},
  organization={IEEE}
}
```

## License

This project is released under the [MIT License](LICENSE).
