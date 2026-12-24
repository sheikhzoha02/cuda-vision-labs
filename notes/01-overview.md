# Overview

These labs are a GPU computer-vision sequence in PyTorch.

They start with small classifiers and then add the ideas used in later vision systems:

1. multilayer perceptrons
2. convolutional networks
3. transfer learning
4. recurrent video models
5. generative models

## Why CUDA matters here

The notebooks train neural networks. A GPU speeds up the matrix and convolution work in each batch. Several notebooks select the device with:

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

## Lab map

| Lab | Main skill |
|---|---|
| Exercise 1 | Train and evaluate an MLP |
| Exercise 2 | Compare MLP and CNN, then study regularization |
| Exercise 3 | Fine-tune pretrained ImageNet models |
| Exercise 4 | Model short videos with ConvLSTM, LSTM, and GRU |
| Exercise 5 | Learn a latent image representation with a VAE |
| Exercise 6 | Generate images with conditional GAN and DCGAN |

## How to read the repo

Each exercise folder contains:

- a Jupyter notebook with code and plots
- an HTML export of the same notebook

Start with the notebook if you want to rerun cells. Use the HTML file if you only want to read the saved outputs.
