# Deep Learning from Scratch

I worked through chapters 2–7 of *밑바닥부터 시작하는 딥러닝* by 사이토 고키, writing one notebook per chapter. I started with logic gates and ended up training a small convolutional network on handwritten digits.

I used NumPy for the networks and their gradients, Keras for loading MNIST and preparing labels, and Matplotlib for the plots.

## Chapter notebooks

| Chapter | What I worked on |
| --- | --- |
| [02 · Perceptrons](ch02.ipynb) | Built AND, NAND and OR gates and combined them to make XOR. |
| [03 · Neural networks](ch03.ipynb) | Plotted activation functions and compared single-image and batch inference on MNIST. |
| [04 · Learning](ch04.ipynb) | Used finite differences to estimate gradients for a two-layer network. |
| [05 · Backpropagation](ch05.ipynb) | Worked through a shopping example, then implemented forward and backward passes for a two-layer classifier. |
| [06 · Training techniques](ch06.ipynb) | Compared optimizers and explored weight initialization, dropout and batch normalization. |
| [07 · Convolutional networks](ch07.ipynb) | Used `im2col` and `col2im` to implement convolution and pooling, then trained a small CNN on a subset of MNIST. |

## One experiment from Chapter 6

I wanted to see how four optimizers moved across the same loss surface. I started each at $(-7, 2)$ and plotted 30 steps on $f(x,y) = x^2/20 + y^2$.

![Update paths for SGD, Momentum, AdaGrad and Adam on the same quadratic function](assets/optimizer_paths.png)

SGD zigzags along the steeper axis, while AdaGrad takes smaller steps as it approaches the minimum. Each optimizer uses its own learning rate in [the notebook](ch06.ipynb).

## Shared notebooks

- [functions.ipynb](functions.ipynb) — activation functions, losses and image reshaping utilities
- [layers.ipynb](layers.ipynb) — forward and backward passes for dense and convolutional layers
- [optimizers.ipynb](optimizers.ipynb) — SGD, Momentum, AdaGrad and Adam

## Reading the notebooks

The notebooks include saved outputs from my study sessions. Chapters 4–7 import neighboring notebooks with `import_ipynb`, so keep the files together and use the repository folder as the working directory. In Colab, opening a single notebook does not copy the other files into the runtime.

The two inference examples in Chapter 3 use the book's [sample weights](https://github.com/oreilly-japan/deep-learning-from-scratch/blob/master/ch03/sample_weight.pkl). The weights are not bundled here. Place the trusted book file at `pickle/sample_weight.pkl` relative to the working directory. In the original Colab cells, `__path__` stands for the repository folder. The full numerical-gradient loop in Chapter 4 is slow, so I suggest starting with a small example and comparing it with Chapter 5.

[Book code and reference examples](https://github.com/oreilly-japan/deep-learning-from-scratch)
