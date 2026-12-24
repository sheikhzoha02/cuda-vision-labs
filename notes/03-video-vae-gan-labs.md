# Video, VAE, and GAN labs

## Exercise 4: action recognition

This lab works with short KTH action videos resized to 64x64.

The model has three parts:

1. a convolutional encoder for each frame
2. a recurrent module over the frame sequence
3. a classifier

The recurrent module is compared in three forms:

- PyTorch LSTM
- PyTorch GRU
- a ConvLSTM implemented in the notebook

ConvLSTM keeps spatial structure in the recurrent state. That is useful for video, where both appearance and location change over time.

## Exercise 5: convolutional VAE

A variational autoencoder learns to compress an image into a latent vector and reconstruct it.

The loss combines:

- reconstruction error
- KL divergence, which keeps the latent space close to a normal distribution

The notebook trains a convolutional VAE, plots losses, inspects latent reconstructions, and discusses overfitting. An FID outline is included, but the second question was not completed with results.

## Exercise 6: GANs

Exercise 6.1 trains a conditional GAN on FashionMNIST. The generator receives noise plus a class label and tries to create a clothing image of that class. The discriminator tries to separate real and generated images.

Exercise 6.2 trains a DCGAN-style fully convolutional model on CelebA to generate face images. Training is tracked with Weights & Biases.

The extra notebook explores a VAE / GAN style generative setup.

## What these labs show

After classification, the labs move to structured outputs:

- video labels from a frame sequence
- reconstructed or generated images from a latent code

Those tasks need different losses and architectures, but they still use the same PyTorch training loop.
