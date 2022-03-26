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
* &#x23; of training epochs: 1 (More than 1 epoch seem to result in overfitting)

# Quantitative Comparison with [BASE／BC_H13 v20220210](BASE%EF%BC%8FBC_H13-v20220210) as the Baseline

Please refer to [Methods and Metrics in Performance Comparison and Evaluation](Methods-and-Metrics-in-Performance-Comparison-and-Evaluation) for the evaluation method and the meaning of each metric.

2500 sets of duplicate mahjong for the 1vs3 and 3vs1 styles, respectively, and 1667 sets for the 2vs2 style. All games are half-length.

|                    |       | average                | variance<br/>(unbiased) | 99% CI LL              | 95% CI LL              | 95% CI UL              | 99% CI UL              |
| ------------------ | ----: | ---------------------: | --------------------: | ---------------------: | ---------------------: | ---------------------: | ---------------------: |
| 1vs3 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 1vs3 ranking       |       |   2.457×10<sup>0</sup> |  1.306×10<sup>0</sup> |   2.428×10<sup>0</sup> |   2.435×10<sup>0</sup> |   2.479×10<sup>0</sup> |   2.486×10<sup>0</sup> |
| 1vs3 grading point |       |  -1.631×10<sup>1</sup> |  2.526×10<sup>4</sup> |  -2.040×10<sup>1</sup> |  -1.943×10<sup>1</sup> |  -1.319×10<sup>1</sup> |  -1.222×10<sup>1</sup> |
| 1vs3 soul point    |       |  1.488×10<sup>-2</sup> | 1.508×10<sup>-1</sup> |  4.875×10<sup>-3</sup> |  7.268×10<sup>-3</sup> |  2.249×10<sup>-2</sup> |  2.488×10<sup>-2</sup> |
| 1vs3 top rate      |       |  2.760×10<sup>-1</sup> | 1.998×10<sup>-5</sup> |  2.645×10<sup>-1</sup> |  2.672×10<sup>-1</sup> |  2.848×10<sup>-1</sup> |  2.875×10<sup>-1</sup> |
| 1vs3 quinella rate |       |  5.198×10<sup>-1</sup> | 2.496×10<sup>-5</sup> |  5.069×10<sup>-1</sup> |  5.100×10<sup>-1</sup> |  5.296×10<sup>-1</sup> |  5.327×10<sup>-1</sup> |
| 1vs3 ranking diff  |       | -5.733×10<sup>-2</sup> |  2.322×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -3.226×10<sup>-2</sup> | -2.188×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 2vs2 # of games    | 10002 |                        |                       |                        |                        |                        |                        |
| 2vs2 ranking       |       |   2.428×10<sup>0</sup> |  1.279×10<sup>0</sup> |   2.399×10<sup>0</sup> |   2.406×10<sup>0</sup> |   2.450×10<sup>0</sup> |   2.457×10<sup>0</sup> |
| 2vs2 grading point |       |  -1.125×10<sup>1</sup> |  2.442×10<sup>4</sup> |  -1.528×10<sup>1</sup> |  -1.431×10<sup>1</sup> |  -8.187×10<sup>0</sup> |  -7.224×10<sup>0</sup> |
| 2vs2 soul point    |       |  2.461×10<sup>-2</sup> | 1.480×10<sup>-1</sup> |  1.470×10<sup>-2</sup> |  1.707×10<sup>-3</sup> |  3.215×10<sup>-2</sup> |  3.452×10<sup>-2</sup> |
| 2vs2 top rate      |       |  2.794×10<sup>-1</sup> | 1.007×10<sup>-5</sup> |  2.712×10<sup>-1</sup> |  2.732×10<sup>-1</sup> |  2.856×10<sup>-1</sup> |  2.876×10<sup>-1</sup> |
| 2vs2 quinella rate |       |  5.302×10<sup>-1</sup> | 1.245×10<sup>-5</sup> |  5.211×10<sup>-1</sup> |  5.233×10<sup>-1</sup> |  5.371×10<sup>-1</sup> |  5.393×10<sup>-1</sup> |
| 2vs2 ranking diff  |       | -1.439×10<sup>-1</sup> |  1.658×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -1.227×10<sup>-1</sup> | -1.139×10<sup>-1</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 3vs1 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 3vs1 ranking       |       |   2.482×10<sup>0</sup> |  1.260×10<sup>0</sup> |   2.453×10<sup>0</sup> |   2.460×10<sup>0</sup> |   2.504×10<sup>0</sup> |   2.511×10<sup>0</sup> |
| 3vs1 grading point |       |  -1.749×10<sup>1</sup> |  2.458×10<sup>4</sup> |  -2.153×10<sup>1</sup> |  -2.056×10<sup>1</sup> |  -1.442×10<sup>1</sup> |  -1.345×10<sup>1</sup> |
| 3vs1 soul point    |       |  6.410×10<sup>-3</sup> | 1.461×10<sup>-1</sup> | -3.707×10<sup>-3</sup> | -1.352×10<sup>-3</sup> |  1.363×10<sup>-2</sup> |  1.599×10<sup>-2</sup> |
| 3vs1 top rate      |       |  2.572×10<sup>-1</sup> | 6.369×10<sup>-6</sup> |  2.507×10<sup>-1</sup> |  2.523×10<sup>-1</sup> |  2.621×10<sup>-1</sup> |  2.637×10<sup>-1</sup> |
| 3vs1 quinella rate |       |  5.084×10<sup>-1</sup> | 8.331×10<sup>-6</sup> |  5.010×10<sup>-1</sup> |  5.027×10<sup>-1</sup> |  5.141×10<sup>-1</sup> |  5.158×10<sup>-1</sup> |
| 3vs1 ranking diff  |       | -7.067×10<sup>-2</sup> |  2.162×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -4.648×10<sup>-2</sup> | -3.646×10<sup>-2</sup> |

## Supplemental: AWR epoch = 2 (probably overfitting)

(FIXME: Buggy results as of 2022/03/26)

|                    |       | average                | variance<br/>(unbiased) | 99% CI LL              | 95% CI LL              | 95% CI UL              | 99% CI UL              |
| ------------------ | ----: | ---------------------: | --------------------: | ---------------------: | ---------------------: | ---------------------: | ---------------------: |
| 1vs3 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 1vs3 ranking       |       |   2.459×10<sup>0</sup> |  1.276×10<sup>0</sup> |   2.430×10<sup>0</sup> |   2.437×10<sup>0</sup> |   2.481×10<sup>0</sup> |   2.488×10<sup>0</sup> |
| 1vs3 grading point |       |  -1.507×10<sup>1</sup> |  2.448×10<sup>4</sup> |  -1.910×10<sup>1</sup> |  -1.814×10<sup>1</sup> |  -1.200×10<sup>1</sup> |  -1.104×10<sup>1</sup> |
| 1vs3 soul point    |       |  1.381×10<sup>-2</sup> | 1.477×10<sup>-1</sup> |  3.909×10<sup>-3</sup> |  6.277×10<sup>-3</sup> |  2.134×10<sup>-2</sup> |  2.371×10<sup>-2</sup> |
| 1vs3 top rate      |       |  2.690×10<sup>-1</sup> | 1.967×10<sup>-5</sup> |  2.576×10<sup>-1</sup> |  2.603×10<sup>-1</sup> |  2.777×10<sup>-1</sup> |  2.804×10<sup>-1</sup> |
| 1vs3 quinella rate |       |  5.163×10<sup>-1</sup> | 2.498×10<sup>-5</sup> |  5.034×10<sup>-1</sup> |  5.065×10<sup>-1</sup> |  5.261×10<sup>-1</sup> |  5.292×10<sup>-1</sup> |
| 1vs3 ranking diff  |       | -5.413×10<sup>-2</sup> |  2.268×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -2.936×10<sup>-2</sup> | -1.909×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 2vs2 # of games    | 10002 |                        |                       |                        |                        |                        |                        |
| 2vs2 ranking       |       |   2.470×10<sup>0</sup> |  1.267×10<sup>0</sup> |   2.441×10<sup>0</sup> |   2.448×10<sup>0</sup> |   2.492×10<sup>0</sup> |   2.499×10<sup>0</sup> |
| 2vs2 grading point |       |  -1.634×10<sup>1</sup> |  2.454×10<sup>4</sup> |  -2.038×10<sup>1</sup> |  -1.941×10<sup>1</sup> |  -1.327×10<sup>1</sup> |  -1.230×10<sup>1</sup> |
| 2vs2 soul point    |       |  1.070×10<sup>-2</sup> | 1.467×10<sup>-1</sup> |  8.333×10<sup>-4</sup> |  3.193×10<sup>-3</sup> |  1.821×10<sup>-2</sup> |  2.057×10<sup>-2</sup> |
| 2vs2 top rate      |       |  2.616×10<sup>-1</sup> | 9.658×10<sup>-6</sup> |  2.536×10<sup>-1</sup> |  2.555×10<sup>-1</sup> |  2.677×10<sup>-1</sup> |  2.696×10<sup>-1</sup> |
| 2vs2 quinella rate |       |  5.158×10<sup>-1</sup> | 1.249×10<sup>-5</sup> |  5.067×10<sup>-1</sup> |  5.089×10<sup>-1</sup> |  5.227×10<sup>-1</sup> |  5.249×10<sup>-1</sup> |
| 2vs2 ranking diff  |       | -6.079×10<sup>-2</sup> |  1.632×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -3.978×10<sup>-2</sup> | -3.107×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 3vs1 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 3vs1 ranking       |       |   2.485×10<sup>0</sup> |  1.256×10<sup>0</sup> |   2.456×10<sup>0</sup> |   2.463×10<sup>0</sup> |   2.507×10<sup>0</sup> |   2.514×10<sup>0</sup> |
| 3vs1 grading point |       |  -1.762×10<sup>1</sup> |  2.442×10<sup>4</sup> |  -2.165×10<sup>1</sup> |  -2.068×10<sup>1</sup> |  -1.456×10<sup>1</sup> |  -1.359×10<sup>1</sup> |
| 3vs1 soul point    |       |  5.210×10<sup>-3</sup> | 1.457×10<sup>-1</sup> | -4.624×10<sup>-3</sup> | -2.272×10<sup>-3</sup> |  1.269×10<sup>-2</sup> |  1.504×10<sup>-2</sup> |
| 3vs1 top rate      |       |  2.556×10<sup>-1</sup> | 6.343×10<sup>-6</sup> |  2.491×10<sup>-1</sup> |  2.507×10<sup>-1</sup> |  2.605×10<sup>-1</sup> |  2.621×10<sup>-1</sup> |
| 3vs1 quinella rate |       |  5.070×10<sup>-1</sup> | 8.332×10<sup>-6</sup> |  4.996×10<sup>-1</sup> |  5.013×10<sup>-1</sup> |  5.127×10<sup>-1</sup> |  5.144×10<sup>-1</sup> |
| 3vs1 ranking diff  |       | -6.013×10<sup>-2</sup> |  2.184×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -3.582×10<sup>-2</sup> | -2.574×10<sup>-2</sup> |

## Supplemental: AWR <var>β</var> = 2.0 (worse than <var>β</var> = 1.0)

(FIXME: Buggy results as of 2022/03/26)

|                    |       | average                | variance<br/>(unbiased) | 99% CI LL              | 95% CI LL              | 95% CI UL              | 99% CI UL              |
| ------------------ | ----: | ---------------------: | --------------------: | ---------------------: | ---------------------: | ---------------------: | ---------------------: |
| 1vs3 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 1vs3 ranking       |       |   2.508×10<sup>0</sup> |  1.235×10<sup>0</sup> |   2.479×10<sup>0</sup> |   2.486×10<sup>0</sup> |   2.530×10<sup>0</sup> |   2.537×10<sup>0</sup> |
| 1vs3 grading point |       |  -2.234×10<sup>1</sup> |  2.543×10<sup>4</sup> |  -2.645×10<sup>1</sup> |  -2.547×10<sup>1</sup> |  -1.921×10<sup>1</sup> |  -1.823×10<sup>1</sup> |
| 1vs3 soul point    |       | -2.870×10<sup>-3</sup> | 1.498×10<sup>-1</sup> | -1.284×10<sup>-2</sup> | -1.046×10<sup>-2</sup> |  4.717×10<sup>-3</sup> |  7.101×10<sup>-3</sup> |
| 1vs3 top rate      |       |  2.591×10<sup>-1</sup> | 1.920×10<sup>-5</sup> |  2.478×10<sup>-1</sup> |  2.505×10<sup>-1</sup> |  2.677×10<sup>-1</sup> |  2.704×10<sup>-1</sup> |
| 1vs3 quinella rate |       |  4.962×10<sup>-1</sup> | 2.500×10<sup>-5</sup> |  4.833×10<sup>-1</sup> |  4.864×10<sup>-1</sup> |  5.060×10<sup>-1</sup> |  5.091×10<sup>-1</sup> |
| 1vs3 ranking diff  |       |  1.107×10<sup>-2</sup> |  2.303×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) |  3.603×10<sup>-2</sup> |  4.638×10<sup>-2</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 2vs2 # of games    | 10002 |                        |                       |                        |                        |                        |                        |
| 2vs2 ranking       |       |   2.483×10<sup>0</sup> |  1.271×10<sup>0</sup> |   2.454×10<sup>0</sup> |   2.461×10<sup>0</sup> |   2.505×10<sup>0</sup> |   2.512×10<sup>0</sup> |
| 2vs2 grading point |       |  -1.810×10<sup>1</sup> |  2.483×10<sup>4</sup> |  -2.216×10<sup>1</sup> |  -2.119×10<sup>1</sup> |  -1.501×10<sup>1</sup> |  -1.404×10<sup>1</sup> |
| 2vs2 soul point    |       |  5.884×10<sup>-3</sup> | 1.472×10<sup>-1</sup> | -3.999×10<sup>-3</sup> | -1.636×10<sup>-3</sup> |  1.340×10<sup>-2</sup> |  1.577×10<sup>-2</sup> |
| 2vs2 top rate      |       |  2.595×10<sup>-1</sup> | 9.607×10<sup>-6</sup> |  2.515×10<sup>-1</sup> |  2.534×10<sup>-1</sup> |  2.656×10<sup>-1</sup> |  2.675×10<sup>-1</sup> |
| 2vs2 quinella rate |       |  5.083×10<sup>-1</sup> | 1.249×10<sup>-5</sup> |  4.992×10<sup>-1</sup> |  5.014×10<sup>-1</sup> |  5.152×10<sup>-1</sup> |  5.174×10<sup>-1</sup> |
| 2vs2 ranking diff  |       | -3.369×10<sup>-2</sup> |  1.624×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) | -1.273×10<sup>-2</sup> | -4.042×10<sup>-3</sup> |
|                    |       |                        |                       |                        |                        |                        |                        |
| 3vs1 # of games    | 10000 |                        |                       |                        |                        |                        |                        |
| 3vs1 ranking       |       |   2.499×10<sup>0</sup> |  1.261×10<sup>0</sup> |   2.470×10<sup>0</sup> |   2.477×10<sup>0</sup> |   2.521×10<sup>0</sup> |   2.528×10<sup>0</sup> |
| 3vs1 grading point |       |  -1.958×10<sup>1</sup> |  2.469×10<sup>4</sup> |  -2.363×10<sup>1</sup> |  -2.266×10<sup>1</sup> |  -1.650×10<sup>1</sup> |  -1.553×10<sup>1</sup> |
| 3vs1 soul point    |       |  2.733×10<sup>-4</sup> | 1.462×10<sup>-1</sup> | -9.578×10<sup>-3</sup> | -7.222×10<sup>-3</sup> |  7.768×10<sup>-3</sup> |  1.012×10<sup>-2</sup> |
| 3vs1 top rate      |       |  2.533×10<sup>-1</sup> | 6.304×10<sup>-6</sup> |  2.468×10<sup>-1</sup> |  2.484×10<sup>-1</sup> |  2.582×10<sup>-1</sup> |  2.598×10<sup>-1</sup> |
| 3vs1 quinella rate |       |  5.000×10<sup>-1</sup> | 8.334×10<sup>-6</sup> |  4.926×10<sup>-1</sup> |  4.943×10<sup>-1</sup> |  5.057×10<sup>-1</sup> |  5.074×10<sup>-1</sup> |
| 3vs1 ranking diff  |       | -3.600×10<sup>-3</sup> |  2.162×10<sup>0</sup> |    N/A<br/>(one-sided) |    N/A<br/>(one-sided) |  2.059×10<sup>-2</sup> |  3.061×10<sup>-2</sup> |
