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
  * Initialization: Transferred from the trained encoder of [BASE／IQL_S3 v20221003](https://github.com/Cryolite/kanachan/wiki/BASE%EF%BC%8FIQL_S3-v20221003)

### Decoder

* Type: Single-layer position-wise feedforward network
  * Dimension: 3072
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Transferred from the trained decoder of [BASE／IQL_S3 v20221003](https://github.com/Cryolite/kanachan/wiki/BASE%EF%BC%8FIQL_S3-v20221003)

## Q Network <var>Q</var>(<var>s</var>, <var>a</var>)

### Encoder

* Type: Transformer encoder layers (the same network structure as the one used for [BERT<sub>BASE</sub>](https://arxiv.org/abs/1810.04805))
  * Dimension: 768
  * &#x23; of heads: 12
  * Dimension of feedforward networks: 3072
  * &#x23; of layers: 12
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Transferred from the trained encoder of [BASE／IQL_S3 v20221003](https://github.com/Cryolite/kanachan/wiki/BASE%EF%BC%8FIQL_S3-v20221003)

### Decoder

* Type: [Dueling network](https://arxiv.org/abs/1511.06581) with two single-layer position-wise feedforward networks
  * Dimension: 3072
  * Activation function: [GELU](https://arxiv.org/abs/1606.08415)
  * Dropout rate in training: 0.1
  * Initialization: Transferred from the trained decoder of [BASE／IQL_S3 v20221003](https://github.com/Cryolite/kanachan/wiki/BASE%EF%BC%8FIQL_S3-v20221003)

## Objective

* Type: [Implicit Q-learning (IQL)](https://arxiv.org/abs/2110.06169)
  * Reward: Game delta of grading points as a Saint 3 player in the Jade room

# Data

## Crawled Game Records

[Crawled Game Records v202007_202109](Crawled-Game-Records-v202007_202109)

## Training Examples

100000000 samples randomly sampled from the crawled game records and shuffled.

# Optimization

## Implicit Q-learning (IQL)

* Discount factor (<var>γ</var>): 1.0
* Expectile (<var>τ</var>): 0.90
* Soft update (Polyak averaging) rate of target networks (<var>α</var>): 0.1
* Optimizer: [LAMB](https://arxiv.org/abs/1904.00962)
* Learning rate: 0.001
* ε: 1.0e-6
* Batch size: 131072
* &#x23; of training epochs: N/A

## Graphs of Loss Functions and Their Gradient Norms

### Graph of Gradient Norm of Q Losses

![Q Gradient Norm](https://user-images.githubusercontent.com/180041/198753349-4079aa80-3ee5-4fb5-991a-aeafdd2a5249.png)

### Graph of Q Losses
 
![Q Loss](https://user-images.githubusercontent.com/180041/198753361-d5771ecb-0755-4f8f-a0f3-f2fadaa902e0.png)

### Graph of Gradient Norm of V Loss

![Value Gradient Norm](https://user-images.githubusercontent.com/180041/198753373-14ab865b-0170-463d-809b-48973e50453e.png)

### Graph of V Loss

![Value Loss](https://user-images.githubusercontent.com/180041/198753384-7b8ccb96-2d79-4c9b-8af2-e4300925d2e5.png)

## Advantage Weighted Regression (AWR)

(TODO)

# Quantitative Comparison with [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210) as the Baseline

(TODO)
