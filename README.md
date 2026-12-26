# RBF Neural Network

A radial basis function (RBF) network with moving centres in Java, applied to predicting the activity of compounds in the Selwood QSAR dataset.

**Course project** · 2019 · Java · Python · MIT · Archived

## Overview

An RBF network has one hidden layer of Gaussian units, each centred on a point of the input space, and a linear output layer [1]. This project implements an RBF network from scratch in which the centres, their widths and the output weights are all learned. It is applied to the Selwood dataset [2]: 31 antifilarial antimycin analogues, each described by 53 molecular descriptors, with their measured biological activity as the target.

The goals were to understand the algorithm in depth, see how its parameters affect performance, track that performance with clear metrics, and preprocess the dataset.

## Method

### Network

Each hidden unit computes a Gaussian of the distance between the input and its centre. The output is the weighted sum of the hidden units plus a bias. Weights start as random values in [−1, 1].

### Training

After each pattern, gradient descent updates three things, all with the same learning rate:

1. the output weights;
2. the position of each centre;
3. the width (σ) of each centre.

The error of each epoch is recorded for the training and the test set.

### Data

`Preprocessing/Preprocessing.ipynb` normalises the descriptors and splits the compounds 70/30 into training and test sets. `Preprocessing/Clustering.ipynb` uses k-means to choose the initial centres.

## Getting started

### Requirements

- A Java JDK
- For the notebooks: Python 3 with NumPy, pandas, scikit-learn and Jupyter

### Run

From the repository root:

```bash
javac -d ./bin ./src/io/github/ghadj/rbfneuralnetwork/*.java
java -cp ./bin io.github.ghadj.rbfneuralnetwork.RBFNNDriver Parameters/parameters.txt
```

`Parameters/parameters.txt` sets the number of centres, input and output neurons, learning rate, initial σ, number of iterations, and the centres, training and test files. Its training and test paths point to `Parameters/`; the prepared files are in `Preprocessing/` (`training.csv`, `test.csv`), so edit the paths or copy the files first. The errors per epoch are written to `errors.txt` and the final weights to `weights.txt`.

## Repository structure

```
src/io/github/ghadj/rbfneuralnetwork/
  RBFNN.java         the network: forward pass and training
  Centre.java        one Gaussian centre and its weights
  RBFNNDriver.java   reads parameters, runs, writes results
Parameters/          parameters file and initial centres
Preprocessing/       raw dataset, preprocessing and clustering notebooks
```

## Context

Developed in 2019 as a course project.

## References

1. J. Moody and C. J. Darken. Fast learning in networks of locally-tuned processing units. *Neural Computation*, 1(2):281–294, 1989. [doi:10.1162/neco.1989.1.2.281](https://doi.org/10.1162/neco.1989.1.2.281)
2. D. L. Selwood, D. J. Livingstone, J. C. W. Comley et al. Structure-activity relationships of antifilarial antimycin analogs: a multivariate pattern recognition study. *Journal of Medicinal Chemistry*, 33(1):136–142, 1990. [doi:10.1021/jm00163a023](https://doi.org/10.1021/jm00163a023)

## License

[MIT](LICENSE) © 2019 Georgios Hadjiantonis
