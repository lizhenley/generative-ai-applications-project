# Generative AI Applications Project

## Project Overview

This project implements a Variational Autoencoder (VAE) using PyTorch to generate handwritten digit images. The model learns patterns from the MNIST dataset and uses a probabilistic latent space to reconstruct existing images and generate new digit-like images.

The project examines training performance, reconstruction quality, generated-image characteristics, and ethical considerations related to synthetic content.

## Dataset

- Dataset: MNIST handwritten digits
- Source: https://yann.lecun.com/exdb/mnist/
- Total images: 70,000
- Original training images: 60,000
- Training subset: 48,000
- Validation subset: 12,000
- Test images: 10,000
- Image dimensions: 28 × 28 pixels
- Classes: Handwritten digits 0–9

The dataset is publicly available and is downloaded automatically using `torchvision.datasets.MNIST`. Dataset files are not included in the repository.

Images are converted to PyTorch tensors with pixel values between 0 and 1. Digit labels are used for dataset inspection but not as targets for training the generative model.

## Model Architecture

The VAE consists of three main components:

- Encoder: Converts flattened images into a hidden representation of 400 features.
- Latent space: Uses a 20-dimensional probability distribution represented by a mean and log variance.
- Decoder: Converts sampled latent vectors into reconstructed or newly generated 28 × 28 grayscale images.

The model uses ReLU activation functions in its hidden layers and a sigmoid activation function in its output layer.

## Training Approach

The model was trained using:

| Setting | Value |
|---|---|
| Framework | PyTorch |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Batch size | 128 |
| Epochs | 10 |
| Random seed | 42 |
| Latent dimensions | 20 |
| Loss function | Binary cross-entropy + KL divergence |

The loss function combines image reconstruction error with KL divergence to encourage a structured latent space suitable for generation.

## Results

The initial model run produced the following results:

| Metric | Result |
|---|---:|
| Initial training loss | 122.7425 |
| Final training loss | 106.3932 |
| Final validation loss | 106.8171 |
| Test reconstruction MSE | 0.013477 |
| Generated samples | 25 |

Training and validation losses decreased over the 10 epochs, indicating that the model learned to represent patterns in the handwritten digit images.

The generated images demonstrated recognizable digit shapes and variation in handwriting styles. Some samples were less clear, with overlapping or ambiguous strokes.

For example, Sample 12 resembled a handwritten 2, while Sample 18 contained overlapping strokes that made it difficult to identify a single digit.

These results illustrate both the model's ability to generate new digit-like images and its limitations in producing consistently recognizable outputs.

## Repository Contents

- `generative_model.ipynb` — Data preparation, VAE implementation, training, image generation, and evaluation
- `module_summary.pdf` — Generative AI Analysis and Ethics Report
- `requirements.txt` — Python package dependencies
- `README.md` — Project documentation and reproduction instructions

## Running the Project

1. Open `generative_model.ipynb` in Google Colab or another compatible Jupyter environment.
2. Install the dependencies listed in `requirements.txt`.
3. Run the notebook cells in order.
4. The MNIST dataset will download automatically.
5. Review the training and validation loss plots.
6. Examine the original and reconstructed image comparisons.
7. Review the 25 newly generated images and reconstruction MSE.

A GPU is recommended for faster training but is not required.

## Ethical Considerations

Generated handwritten images may be mistaken for authentic handwritten content if their synthetic origin is not disclosed. Although this project uses a publicly available academic benchmark dataset, the same techniques could be applied to more sensitive handwriting data.

Responsible use includes documenting data
