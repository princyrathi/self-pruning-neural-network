# Self Pruning Neural Network

This project implements a neural network that prunes its own weights during training using learnable gates.

## Results

| Lambda | Accuracy | Sparsity |
|--------|---------|---------|
| 1e-5   | ~44%    | ~1.1%   |
| 1e-4   | ~44%    | ~1.5%   |
| 1e-3   | ~39%    | ~1.6%   |

## Observations
- Model accuracy is limited due to fewer training epochs
- Sparsity increases slightly with higher lambda
- More training is needed for better pruning

## Tech Stack
- Python
- PyTorch
- CIFAR-10
