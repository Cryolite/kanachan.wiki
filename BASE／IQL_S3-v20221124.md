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

200000000 samples randomly sampled from the crawled game records and shuffled.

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

![スクリーンショット 2022-11-24 021829](https://user-images.githubusercontent.com/180041/204102337-56706f11-2926-461d-a293-2d73026eff00.png)

### Graph of Q Losses

![スクリーンショット 2022-11-24 021920](https://user-images.githubusercontent.com/180041/204102341-d0028b56-440c-4137-8e1d-7bd5561c9cfa.png)

### Graph of Gradient Norm of V Loss

![スクリーンショット 2022-11-24 021955](https://user-images.githubusercontent.com/180041/204102351-01d261bc-ecbc-438d-a1f6-b51f612a5021.png)

### Graph of V Loss

![スクリーンショット 2022-11-24 022116](https://user-images.githubusercontent.com/180041/204102357-b5a18d16-b10a-4aa7-949c-a049b76a90b7.png)

## Advantage Weighted Regression (AWR)

(TODO)

### Graph of Gradient Norm of Loss

![スクリーンショット 2022-12-06 060809](https://user-images.githubusercontent.com/180041/205743670-a03abcad-2b57-4bee-847b-235aa0dbf43e.png)

### Graph of Q Loss

![スクリーンショット 2022-12-06 061015](https://user-images.githubusercontent.com/180041/205743744-260efcf7-ef51-49e6-8b7b-f5a9b1e994c7.png)

# Quantitative Comparison with [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210) as the Baseline

(TODO)
