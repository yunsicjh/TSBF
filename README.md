
# TSBF

<div align="center">

<a href="https://pytorch.org/get-started/locally/"><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-ee4c2c?logo=pytorch&logoColor=white"></a>
<a href="https://pytorchlightning.ai/"><img alt="Lightning" src="https://img.shields.io/badge/-Lightning-792ee5?logo=pytorchlightning&logoColor=white"></a>
<a href="https://hydra.cc/"><img alt="Config: Hydra" src="https://img.shields.io/badge/Config-Hydra-89b8cd"></a>
<a href="https://github.com/ashleve/lightning-hydra-template"><img alt="Template" src="https://img.shields.io/badge/-Lightning--Hydra--Template-017F2F?style=flat&logo=github&labelColor=gray"></a><br>
[![Paper](http://img.shields.io/badge/paper-arxiv.1001.2234-B31B1B.svg)](https://www.nature.com/articles/nature14539)
</div>

## Overview

**TSBF** (Temporal-Spatial Alignment with Hierarchical Token Bottleneck Fusion) is a multimodal sentiment analysis framework that intelligently aligns temporal and spatial information across different modalities (text, audio, and vision) using hierarchical token bottleneck fusion.
(When the paper is accepted, the core code will be released.)

### Key Features

- 🎯 **Temporal-Spatial Alignment**: Advanced alignment mechanism for multimodal sequences
- 🔗 **Hierarchical Token Bottleneck**: Efficient information fusion with token bottleneck mechanism
- 📊 **Multi-Dataset Support**: Compatible with MOSEI, MOSI, and SIMS datasets
- ⚡ **Flexible Configuration**: Built on Hydra for easy configuration management
- 🚀 **Production Ready**: Supports CPU, GPU, and DDP training

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Configuration](#configuration)

## Installation

### Requirements

- Python 3.10+
- PyTorch 2.0+
- CUDA 11.8 (for GPU support)

### Setup Steps

1. **Clone the repository**
	```bash
	git clone <repository-url>
	cd TSBF
	```

2. **Create and activate virtual environment**
	```bash
	python -m venv venv
	source venv/bin/activate  # On Windows: venv\Scripts\activate
	```

3. **Install dependencies**
	```bash
	pip install -r requirements.txt
	```

4. **Download datasets**
   
	Download the datasets from [MMSA](https://github.com/thuiar/MMSA) and place them in the `data/` directory.

5. **Download pre-trained models**
   
	Download the following models and place them in the `pre_models/` directory:
	- [BERT-base-uncased](https://huggingface.co/google-bert/bert-base-uncased)
	- [BERT-base-Chinese](https://huggingface.co/google-bert/bert-base-chinese)

## Quick Start

### Training

Train the model with default configuration:

```bash
# Train on CPU
python src/train.py trainer=cpu

# Train on GPU
python src/train.py trainer=gpu
```

Train with a specific experiment configuration:

```bash
python src/train.py experiment=mosei.yaml
```


## Usage

### Custom Configuration

Override any parameter from the command line:

```bash
# Modify training parameters
python src/train.py trainer.max_epochs=20 data.batch_size=64

# Switch to a different dataset
python src/train.py data=mosi.yaml

# Enable different logger
python src/train.py logger=wandb.yaml
```

### Available Datasets

- **MOSEI**: Multimodal Opinion Sentiment and Emotion Intensity
- **MOSI**: Multimodal Opinion Sentiment Intensity
- **SIMS**: Short-form video multimodal sentiment dataset

Configure via:
```bash
python src/train.py data=<dataset_name>.yaml
```

### Experiment Tracking

The framework supports multiple logging backends:

```bash
python src/train.py logger=wandb.yaml      # Weights & Biases
python src/train.py logger=tensorboard.yaml # TensorBoard
```

## Project Structure

```
TSBF/
├── src/
│   ├── train.py              # Training script
│   ├── eval.py               # Evaluation script
│   ├── data/                 # Data modules
│   │   └── components/       # Dataset implementations
│   ├── models/               # Model definitions
│   │   ├── msa.py           # Main model
│   │   └── components/      # Model components
│   └── utils/                # Utility functions
├── configs/                  # Hydra configuration files
│   ├── experiment/          # Experiment configurations
│   ├── data/                # Data configurations
│   ├── model/               # Model configurations
│   ├── trainer/             # Trainer configurations
│   └── logger/              # Logger configurations
├── tests/                    # Unit tests
├── data/                     # Dataset directory
├── logs/                     # Training logs
└── pre_models/              # Pre-trained model weights
```

## Configuration

This project uses [Hydra](https://hydra.cc/) for configuration management. Configuration files are located in the `configs/` directory.

For more detailed information about Hydra, visit the [Lightning-Hydra-Template](https://github.com/ashleve/lightning-hydra-template) documentation.

## Citation

If you use this code in your research, please cite:

```bibtex

```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

## Acknowledgements

- Built with [PyTorch Lightning](https://pytorch-lightning.readthedocs.io/)
- Configuration managed by [Hydra](https://hydra.cc/)
- Based on the [Lightning-Hydra-Template](https://github.com/ashleve/lightning-hydra-template)

## Support

For issues, questions, or suggestions, please open an [GitHub Issue](../../issues).

