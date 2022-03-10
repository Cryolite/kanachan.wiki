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
  * Initialization: Transferred from the trained encoder of [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210)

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
  * Initialization: Transferred from the trained encoder of [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210)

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

[Crawled Game Records v202007_202107](Crawled-Game-Records-v202007_202107)

## Training Examples

100044800 samples randomly sampled from the crawled game records and shuffled.

# Optimization

## Implicit Q-learning (IQL)

* Expectile (<var>τ</var>): 0.9
* Soft update (Polyak averaging) rate of target networks (<var>α</var>): 0.1
* Optimizer: [LAMB](https://arxiv.org/abs/1904.00962)
* Learning rate: 0.001
* ε: 1.0e-6
* Batch size: 4096
* &#x23; of training epochs: 1

## Advantage Weighted Regression (AWR)

* Inverse temperature (<var>β</var>): 1.0
* Optimizer: [LAMB](https://arxiv.org/abs/1904.00962)
* Learning rate: 0.001
* ε: 1.0e-6
* Batch size: 4096
* &#x23; of training epochs: 1

# Quantitative Comparison with [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210) as the Baseline

Please refer to [Methods and Metrics in Performance Comparison and Evaluation](Methods-and-Metrics-in-Performance-Comparison-and-Evaluation) for the evaluation method and the meaning of each metric.

2500 sets of duplicate mahjong for the 1vs3 and 3vs1 styles, respectively, and 1666 sets for the 2vs2 style. All games are half-length.

|                    |       | average                | variance<br/>(unbiased) | 99% CI LL              | 95% CI LL              | 95% CI UL              | 99% CI UL              |
| ------------------ | ----: | ---------------------: | --------------------: | ---------------------: | ---------------------: | ---------------------: | ---------------------: |
| 1vs3 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 1vs3 ranking       |       |   2.432×10<sup>0</sup> |  1.274×10<sup>0</sup> |   2.403×10<sup>0</sup> |   2.410×10<sup>0</sup> |   2.454×10<sup>0</sup> |   2.461×10<sup>0</sup> |
| 1vs3 grading point |       |  -1.145×10<sup>1</sup> |  2.428×10<sup>4</sup> |  -1.546×10<sup>1</sup> |  -1.450×10<sup>1</sup> |  -8.396×10<sup>0</sup> |  -7.436×10<sup>0</sup> |
| 1vs3 soul point    |       |  2.308×10<sup>-2</sup> | 1.475×10<sup>-1</sup> |  1.319×10<sup>-2</sup> |  1.555×10<sup>-2</sup> |  3.061×10<sup>-2</sup> |  3.297×10<sup>-2</sup> |
| 1vs3 top rate      |       |  2.772×10<sup>-1</sup> | 2.004×10<sup>-5</sup> |  2.657×10<sup>-1</sup> |  2.684×10<sup>-1</sup> |  2.860×10<sup>-1</sup> |  2.887×10<sup>-1</sup> |
| 1vs3 quinella rate |       |  5.277×10<sup>-1</sup> | 2.493×10<sup>-5</sup> |  5.148×10<sup>-1</sup> |  5.179×10<sup>-1</sup> |  5.375×10<sup>-1</sup> |  5.406×10<sup>-1</sup> |
| 1vs3 ranking diff  |       | -9.027×10<sup>-2</sup> |  2.364×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -6.498×10<sup>-2</sup> | -5.450×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 2vs2 # of games    |  9996 |                        |                       |                        |                        |                        |                        |
| 2vs2 ranking       |       |   2.461×10<sup>0</sup> |  1.263×10<sup>0</sup> |   2.432×10<sup>0</sup> |   2.439×10<sup>0</sup> |   2.483×10<sup>0</sup> |   2.490×10<sup>0</sup> |
| 2vs2 grading point |       |  -1.530×10<sup>1</sup> |  2.450×10<sup>4</sup> |  -1.933×10<sup>1</sup> |  -1.837×10<sup>1</sup> |  -1.223×10<sup>1</sup> |  -1.127×10<sup>1</sup> |
| 2vs2 soul point    |       |  1.359×10<sup>-2</sup> | 1.464×10<sup>-1</sup> |  3.730×10<sup>-3</sup> |  6.088×10<sup>-3</sup> |  2.109×10<sup>-2</sup> |  2.345×10<sup>-2</sup> |
| 2vs2 top rate      |       |  2.623×10<sup>-1</sup> | 1.935×10<sup>-5</sup> |  2.510×10<sup>-1</sup> |  2.537×10<sup>-1</sup> |  2.709×10<sup>-1</sup> |  2.736×10<sup>-1</sup> |
| 2vs2 quinella rate |       |  5.211×10<sup>-1</sup> | 2.497×10<sup>-5</sup> |  5.082×10<sup>-1</sup> |  5.113×10<sup>-1</sup> |  5.309×10<sup>-1</sup> |  5.340×10<sup>-1</sup> |
| 2vs2 ranking diff  |       | -7.653×10<sup>-2</sup> |  1.764×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -5.468×10<sup>-2</sup> | -4.562×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 3vs1 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 3vs1 ranking       |       |   2.479×10<sup>0</sup> |  1.261×10<sup>0</sup> |   2.450×10<sup>0</sup> |   2.457×10<sup>0</sup> |   2.501×10<sup>0</sup> |   2.508×10<sup>0</sup> |
| 3vs1 grading point |       |  -1.707×10<sup>1</sup> |  2.458×10<sup>4</sup> |  -2.111×10<sup>1</sup> |  -2.014×10<sup>1</sup> |  -1.400×10<sup>1</sup> |  -1.303×10<sup>1</sup> |
| 3vs1 soul point    |       |  7.330×10<sup>-3</sup> | 1.461×10<sup>-1</sup> | -2.517×10<sup>-3</sup> | -1.620×10<sup>-4</sup> |  1.482×10<sup>-2</sup> |  1.718×10<sup>-2</sup> |
| 3vs1 top rate      |       |  2.581×10<sup>-1</sup> | 1.915×10<sup>-5</sup> |  2.468×10<sup>-1</sup> |  2.495×10<sup>-1</sup> |  2.667×10<sup>-1</sup> |  2.694×10<sup>-1</sup> |
| 3vs1 quinella rate |       |  5.102×10<sup>-1</sup> | 2.499×10<sup>-5</sup> |  4.973×10<sup>-1</sup> |  5.004×10<sup>-1</sup> |  5.200×10<sup>-1</sup> |  5.231×10<sup>-1</sup> |
| 3vs1 ranking diff  |       | -8.413×10<sup>-2</sup> |  2.080×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -6.041×10<sup>-2</sup> | -5.057×10<sup>-2</sup> |
