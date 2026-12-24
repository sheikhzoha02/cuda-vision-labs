# Classification labs

## Exercise 1: MLP on FashionMNIST

FashionMNIST contains 28x28 grayscale clothing images in 10 classes.

This lab:

- trains an MLP classifier
- plots train and evaluation loss and accuracy
- shows a confusion matrix
- uses Optuna to search hyperparameters such as depth or hidden size
- visualizes gradient norms during training

The point is to learn the full supervised loop: data loaders, forward pass, loss, backward pass, and evaluation.

## Exercise 2: CNN on CIFAR-10

CIFAR-10 contains 32x32 color images in 10 classes.

This lab:

- compares the earlier MLP with a small CNN
- visualizes kernels and activations from the first convolution layers
- compares no regularization, L1, and L2
- compares training with and without data augmentation

A CNN uses local filters, so it usually beats an MLP on images. Regularization and augmentation are then used to reduce overfitting.

## Exercise 3: transfer learning

Exercise 3.1 fine-tunes pretrained models:

- ResNet-18
- VGG-19
- ConvNeXt

It also compares:

- full fine-tuning
- a frozen feature extractor with a new classifier
- a two-stage recipe: train the classifier first, then unfreeze and fine-tune

CutMix, random crop, and color jitter are used as training augmentations.

Exercise 3.2 repeats fine-tuning on a car dataset and studies the training recipe: augmentations, optimizer, learning-rate schedule, classifier head, and loss.

## What these labs show

Classification quality depends on more than the network name. Data pipeline, augmentation, regularization, and whether pretrained features are frozen all change the result.
