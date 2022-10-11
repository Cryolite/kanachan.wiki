# Model

## Value Network <var>V</var>(<var>s</var>)

### Encoder

* Type: Transformer encoder layers (the same network structure as the one used for [BERT<sub>BASE</sub>](https://arxiv.org/abs/1810.04805))
  * Dimension: 768
  * &#x23; of heads: 12
  * Dimension of feedforward networks: 3072
  * &#x23; of layers: 12
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Random

### Decoder

* Type: Single-layer position-wise feedforward network
  * Dimension: 3072
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Random

## Q Network <var>Q</var>(<var>s</var>, <var>a</var>)

### Encoder

* Type: Transformer encoder layers (the same network structure as the one used for [BERT<sub>BASE</sub>](https://arxiv.org/abs/1810.04805))
  * Dimension: 768
  * &#x23; of heads: 12
  * Dimension of feedforward networks: 3072
  * &#x23; of layers: 12
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Random

### Decoder

* Type: [Dueling network](https://arxiv.org/abs/1511.06581) with two single-layer position-wise feedforward networks
  * Dimension: 3072
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Random

## Objective

* Type: [Implicit Q-learning (IQL)](https://arxiv.org/abs/2110.06169)
  * Reward: Game delta of grading points as a Saint 3 player in the Jade room

# Data

## Crawled Game Records

[Crawled Game Records v202007_202109](Crawled-Game-Records-v202007_202109)

## Training Examples

110000000 samples randomly sampled from the crawled game records and shuffled.

(Since there is a large jump in the value of one of the Q loss functions after 120000000 samples, the point where the loss function has the lowest value is taken before that point.)

# Optimization

## Implicit Q-learning (IQL)

* Discount factor (<var>γ</var>): 1.0
* Expectile (<var>τ</var>): 0.90
* Soft update (Polyak averaging) rate of target networks (<var>α</var>): 0.1
* Optimizer: [LAMB](https://arxiv.org/abs/1904.00962)
* Learning rate: 0.001
* ε: 1.0e-6
* Batch size: 65536
* &#x23; of training epochs: N/A

## Graphs of Loss Functions and Their Gradient Norms

### Graph of Gradient Norm of Q Losses

![q-gradient-norm](https://user-images.githubusercontent.com/180041/195124026-18ce1f24-529d-4f90-a05b-75b13dcd92ab.png)

### Graph of Q Losses

![q-loss](https://user-images.githubusercontent.com/180041/195124291-82546025-9a73-4672-94f7-ef9e3e45753b.png)
 
### Graph of Gradient Norm of V Loss

![value-gradient-norm](https://user-images.githubusercontent.com/180041/195124442-b7bec944-dc7b-4a3f-af16-82073dc17b7a.png)

### Graph of V Loss

![value-loss](https://user-images.githubusercontent.com/180041/195124562-7ec3c963-3058-4118-816c-650cfb47f016.png)

## Advantage Weighted Regression (AWR)

(TODO)

# Quantitative Comparison with [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210) as the Baseline

(TODO)
