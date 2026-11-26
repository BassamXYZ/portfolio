---
title: "CNN From Scratch, Using Only NumPy"
url: "cnn-from-zero"
summary: "A convolutional neural network built from first principles in NumPy, with hand-derived backpropagation checked against numerical gradients."
date: "2025-11-01T12:00:00+03:00"
featured: true
order: 3
role: "Personal project"
tags: ["Deep learning", "Mathematics", "Numerical verification"]
stack: ["Python", "NumPy"]
github: "https://github.com/BassamXYZ/cnn-from-zero"
image:
  url: "/images/cnn-from-zero.webp"
  alt: "Diagram of a convolutional neural network architecture"
---

## 01 — Overview

It is easy to call `model.fit()` without knowing what a convolution, a backward pass or a weight update really does. To close that gap I built a small convolutional neural network for handwritten digits using **NumPy only**: no PyTorch, no TensorFlow, no automatic differentiation. Every forward pass and every gradient is derived and coded by hand.

What came out of it:

- A working digit classifier with **1,150 trainable parameters** and **91.35%** test accuracy on 2,000 held-out MNIST digits.
- A numerical **gradient check** that verifies each layer's backpropagation against finite differences.
- A real bug found by that check: my max-pooling backward pass was passing gradient to only one window, and the network still seemed to learn.

## 02 — Architecture

```text
28×28×1 ─► Conv 4×(5×5) ─► MaxPool 2×2 ─► Conv 4×(5×5×4) ─► MaxPool 2×2 ─► Dense + Softmax ─► 10 classes
           24×24×4          12×12×4        8×8×4              4×4×4          64 → 10
```

- 100 + 400 + 650 = **1,150 parameters**.
- Stride 1, no padding, no convolution biases.
- There is **no ReLU**: max pooling is the only non-linearity before the softmax. Adding ReLU is on my list.
- Cross-entropy loss, plain SGD with one image per step, learning rate 0.005, 10 epochs.
- Trained on the first 10,000 rows of the Kaggle Digit Recognizer data and tested on the next 2,000.

## 03 — The backward pass

- **Softmax layer.** The cross-entropy gradient goes through the softmax Jacobian to the weights, biases and input.
- **Max pooling.** The gradient is routed only to the pixel that held the maximum in each 2×2 window.
- **Convolution.** The gradient for the filters is the sum, over all window positions, of the input patch times the upstream gradient. The gradient for the input is a full convolution of the upstream gradient with the filters rotated by 180°.

```text
dL/dW[f]   = Σ over (i, j)  of  X[i:i+5, j:j+5] · dL/dY[i, j, f]
dL/dX      = full-convolution( dL/dY , rot180(W) )
```

## 04 — Results

| | Value |
| --- | --- |
| Test accuracy, 2,000 held-out digits | 91.35% |
| Accuracy before the max-pool fix | 88.3% |
| Training time | 252 s per epoch, pure Python loops, on Intel Core i7-6600U |

## 05 — What I learned

- **A model that trains is not a model that is correct.** Loss going down hid a broken gradient. A numerical check is cheap and caught what training curves did not.
- **Convolution backpropagation is a convolution.** The input gradient is a full convolution with flipped filters, which explains the padding and rotation in the code.
- **Where the time goes.** Looping over positions in Python is far slower than the framework equivalent, which shows why libraries rewrite convolution as matrix multiplication.

## 06 — Limitations and next steps

- Slow by design; an `im2col` rewrite would vectorize the convolutions.
- No ReLU, biases, padding or stride options, and batch size 1.
- Planned: add ReLU, compare training curves with an equivalent PyTorch model, and add batch normalization to study training stability.

## 07 — Code

- Repository: [github.com/BassamXYZ/cnn-from-zero](https://github.com/BassamXYZ/cnn-from-zero)
- Run `python gradient_check.py` to verify the backward pass, then `python main.py` to train.
