# Training Data Format

There are three formats of training data available for the training programs in this repository: one for supervised learning (SL), one for offline reinforcement learning (offline RL), and one for predicting specific outcomes based on the initial or the final state of a given round. The first format can be obtained by converting Mahjong Soul game records using [`cryolite/kanachan.annotate`](https://github.com/Cryolite/kanachan/tree/main/src/annotation). The second format can be derived by transforming the annotated data in the first format using [`bin/annotate4rl/annotate4rl.py`](https://github.com/Cryolite/kanachan/tree/feature/iql-qv/bin/annotate4rl#annotate4rlpy-python-program). The last format can be obtained by converting the annotated data in the first format using (TODO).

## Common Conventions

See [[v3]Notes on Training Data ‐ Common Conventions](https://github.com/Cryolite/kanachan/wiki/%5Bv3%5DNotes-on-Training-Data-%E2%80%90-Common-Conventions).

## State Features

In this document, a *state* refers to either the very beginning of a particular round of a game, the very end of a particular round of a game, or a decision-making point for a player. *Features* of a state refer to various pieces of information related to that state. Features of a state can be divided into four categories: "sparse features," "numeric features," "progression features," and "candidate features." *Sparse features* are categorical data related to the state, cannot be interpreted numerically, and do not pertain to the game progression up to that state. *Numeric features* are data related to the state that can be interpreted numerically, and do not pertain to the game progression up to that state. *Progression features* are data related to the game progression leading up to that state. *Candidate features*, or simply *candidates*, are defined only if the state is a decision-making point and consist of all possible actions that can be chosen at that point.

The following will describe the specifications of state features.

### Sparse Features

All sparse features are an non-negative integers. The meaning of each integer is as follows.

| Title                               | Value                                                | Note                            |
|-------------------------------------|------------------------------------------------------|---------------------------------|
| Room                                | `0`: Bronze Room (銅の間)<br/>`1`: Silver Room (銀の間)<br/>`2`: Gold Room (金の間)<br/>`3`: Jade Room (玉の間)<br/>`4`: Throne Room (王座の間) ||
| Game Style                          | `5`: quarter-length game (dong feng zhan, 東風戦)<br/>`6`: half-length game (ban zhuang zhan, 半荘戦) ||
| Grade of the decision-making player | `7` ~ `22`                                           | `7 + grade`                     |
| Grade of the right player           | `23` ~ `38`                                          | `23 + grade`                    |
| Grade of the player across          | `39` ~ `54`                                          | `39 + grade`                    |
| Grade of the left player            | `55` ~ `70`                                          | `55 + grade`                    |
| Seat of the decision-making player  | `71` ~ `74`                                          | `71 + seat`                     |
| Game Wind (Chang, 場)               | `75`: East (東場)<br/>`76`: South (南場)<br/>`77`: West (西場) |                        |
| Round (Ju, 局)                      | `78` ~ `81`                                          | `78 + round`                    |
| # of Left Tiles to Draw             | `82` ~ `151`                                         | `82 + (# of left tiles)`        |
| Dora Indicator                      | `152` ~ `188`                                        | `152 + tile`                    |
| 2nd Dora Indicator                  | `189` ~ `225`                                        | optional, `189 + tile`          |
| 3rd Dora Indicator                  | `226` ~ `262`                                        | optional, `226 + tile`          |
| 4th Dora Indicator                  | `263` ~ `299`                                        | optional, `263 + tile`          |
| 5th Dora Indicator                  | `300` ~ `336`                                        | optional, `300 + tile`          |
| Hand (shou pai, 手牌)               | `337` ~ `472`                                        | (combination, see below)        |
| Drawn Tile (zimo pai, 自摸牌)       | `473` ~ `509`                                        | optional, `473 + tile`          |
| &lt;PADDING&gt;                     | `510`                                                | (used for padding)              |

The following is how a tile in the hand is represented:

| Tile                                     | Value |
|------------------------------------------|-------|
| Red 5m                                   | 337   |
| First 1m                                 | 338   |
| Second 1m                                | 339   |
| Third 1m                                 | 340   |
| Fourth 1m                                | 341   |
| First 2m                                 | 342   |
| Second 2m                                | 343   |
| Third 2m                                 | 344   |
| Fourth 2m                                | 345   |
| First 3m                                 | 346   |
| Second 3m                                | 347   |
| Third 3m                                 | 348   |
| Fourth 3m                                | 349   |
| First 4m                                 | 350   |
| Second 4m                                | 351   |
| Third 4m                                 | 352   |
| Fourth 4m                                | 353   |
| First black 5m                           | 354   |
| Second black 5m                          | 355   |
| Third black 5m                           | 356   |
| First 6m                                 | 357   |
| Second 6m                                | 358   |
| Third 6m                                 | 359   |
| Fourth 6m                                | 360   |
| First 7m                                 | 361   |
| Second 7m                                | 362   |
| Third 7m                                 | 363   |
| Fourth 7m                                | 364   |
| First 8m                                 | 365   |
| Second 8m                                | 366   |
| Third 8m                                 | 367   |
| Fourth 8m                                | 368   |
| First 9m                                 | 369   |
| Second 9m                                | 370   |
| Third 9m                                 | 371   |
| Fourth 9m                                | 372   |
| Red 5p                                   | 373   |
| First 1p                                 | 374   |
| ..... (Likewise for Circle tiles (筒子)) | ...   |
| Red 5s                                   | 409   |
| First 1s                                 | 410   |
| ..... (Likewise for Bamboo tiles (索子)) | ...   |
| Fourth 9s                                | 446   |
| First East                               | 445   |
| Second East                              | 446   |
| Third East                               | 447   |
| Fourth East                              | 448   |
| First South                              | 449   |
| .....                                    | ...   |
| First White Dragon (白)                  | 461   |
| .....                                    | ...   |
| Fourth Red Dragon (中)                   | 472   |

### Numeric Features

All numeric features are an non-negative integers. The meaning of each integer is as follows.

| Element Index | Explanation                                    |
|---------------|------------------------------------------------|
| 0             | The number of counter sticks (ben chang, 本場) |
| 1             | The number of riichi deposits (供託本数)       |
| 2             | The score of the decision-making player        |
| 3             | The score of the right player                  |
| 4             | The score of the player across                 |
| 5             | The score of the left player                   |

### Progression Features

All progression features are a 5-tuple of non-negative integers separated by hyphens, i.e., `ACTOR-TYPE-MOQIE-LIQI-FROM`. These represent the sequence of discards and meldings made from the start of each round to the state in question, arranged in the order they occurred. The meaning of each 5-tuple is as follows.

| Title                  | Values          | Note                                      |
|------------------------|-----------------|-------------------------------------------|
| Begging of Round       | `4-0-2-2-4`     | Always starts with this feature           |
| Discard of Tile (打牌) | `ACTOR-TYPE-MOQIE-LIQI-4` | `TYPE = 1 + TILE`<br/>`MOQIE = 0`: hand discard (tedashi)<br/>`MOQIE = 1`: draw discard (tsumogiri)<br/>`LIQI = 0`: w/o riichi declaration<br/>`LIQI = 1`: w/ riichi declaration |
| Chow (Chi, チー, 吃)   | `ACTOR-TYPE-2-2-FROM`   | `TYPE = 38 + CHI` |
| Pon (peng, ポン, 碰)   | `ACTOR-TYPE-2-2-FROM`  | `TYPE = 128 + PENG` |
| Da Ming Gang (大明槓)  | `ACTOR-TYPE-2-2-FROM` | `TYPE = 168 + TILE`<br/>`TILE` is the discarded tile. |
| An Gang (暗槓)         | `ACTOR-TYPE-2-2-4` | `TYPE = 205 + TILE'` |
| Jia Gang (加槓)        | `ACTOR-TYPE-2-2-4` | `TYPE = 239 + TILE`<br/>`TILE` is the tile newly added to the existing peng. |
| &lt;PADDING&gt;        | `4-276-2-2-4` | (used for padding) |

### Candidate Features

All candidate features (or simply candidates) are a 4-tuple of non-negative integers separated by hyphens, i.e., `TYPE-MOQIE-LIQI-FROM`. The meaning of each 4-tuple is as follows.

| Type of Actions              | Value         | Note                                                                      |
|------------------------------|---------------|---------------------------------------------------------------------------|
| Discarding tile              | `TYPE-MOQIE-LIQI-3`   | `TYPE = TILE`<br/>`MOQIE = 0`: hand discard (tedashi)<br/>`MOQIE = 1`: draw discard (tsumogiri)<br/>`LIQI = 0`: w/o riichi declaration<br/>`LIQI = 1`: w/ riichi declaration |
| An Gang (暗槓)               | `TYPE-2-2-3`  | `TYPE = 37 + TILE'`                                                        |
| Jia Gang (加槓)              | `TYPE-2-2-3`  | `TYPE = 71 + TILE`<br/>`TILE` is the tile newly added to an existing peng. |
| Zimo Hu (自摸和)             | `108-2-2-3`   |                                                                            |
| Jiu Zhong Jiu Pai (九種九牌) | `109-2-2-3`   |                                                                            |
| Skip                         | `110-2-2-3`   |                                                                           |
| Chow (chi, チー, 吃)         | `TYPE-2-2-2`  | `TYPE = 111 + CHI`                                                         |
| Pon (peng, ポン, 碰)         | `TYPE-2-2-FROM` | `TYPE = 201 + PENG`                                                      |
| Da Ming Gang (大明槓)        | `TYPE-2-2-FROM` | `TYPE = 241 + TILE`<br/>`TILE` is the discarded tile.                    |
| Rong (栄和)                  | `278-2-2-FROM` |                                                                           |
| &lt;PADDING&gt;              | `279-2-2-FROM` | (used for padding)                                                        |

## Training Data Format for Supervised Learning (SL)

Roughly speaking, the *training data format for supervised learning* represents the set of triplets, which consist of the situation of a decision-making point (see [Annotate](https://github.com/Cryolite/kanachan/tree/main/src/annotation) for the definition of a *decision-making point*), the actual action taken by the player at that point, and the results of the round and game where that point appears.

In this format, the annotation of a decision-making point is represented by one text line. Each line is tab-separated into 8 fields, and each field is in turn comma-separated into elements. In each line, the first field is for debugging purposes only, the next 4 fields represent the [state features](#state-features) of a decision-making point, the next field represents the actual action taken by the player at that point, and the final two fields represent the round and game results.

### 0th Field: Game UUID

The 0th field consists of the game UUID, which uniquely identifies the game in which the decision-making point appears. This field is for debugging purposes only and is not used for training at all.

### 1st Field: Sparse Features

The 1st field consists of the [sparse features](#sparse-features) of the decision-making point.

### 2nd Field: Numeric Features

The 2nd field consists of the [numeric features](#numeric-features) of the decision-making point.

### 3rd Field: Progression Features

The 3rd field consists of the [progression features](#progression-features) of the decision-making point.

### 4th Field: Candidate Features

The 4th field consists of the [candidate features](#candidate-features) of the decision-making point.

### 5th Field: Actual Action

The 5th field indicates the actual action chosen by the player (indicated by **Seat**) at the decision-making point. This field is the index to one of the possible actions enumerated in the 4th field.

### 6th Field: Round Summary

The 6th field indicates the summary of the round where the decision-making point appears. This field consists of a maximum of 7 elements. This field consists of multiple elements only in the case of double or triple deal-ins (ダブロン, トリプルロン), or the end of a round due to an exhaustive draw (荒牌平局).

| Value | Explanation                                                                                          |
|-------|------------------------------------------------------------------------------------------------------|
| `0`   | Win of the player at the seat `0` by drawing a tile (席`0`の自摸和)                                  |
| `1`   | Win of the player at the seat `1` by drawing a tile (席`1`の自摸和)                                  |
| `2`   | Win of the player at the seat `2` by drawing a tile (席`2`の自摸和)                                  |
| `3`   | Win of the player at the seat `3` by drawing a tile (席`3`の自摸和)                                  |
| `4`   | Win of the player at the seat `0` by dealt-in by the player at the seat `1` (席`1`から席`0`への放銃) |
| `5`   | Win of the player at the seat `0` by dealt-in by the player at the seat `2` (席`2`から席`0`への放銃) |
| `6`   | Win of the player at the seat `0` by dealt-in by the player at the seat `3` (席`3`から席`0`への放銃) |
| `7`   | Win of the player at the seat `1` by dealt-in by the player at the seat `0` (席`0`から席`1`への放銃) |
| `8`   | Win of the player at the seat `1` by dealt-in by the player at the seat `2` (席`2`から席`1`への放銃) |
| `9`   | Win of the player at the seat `1` by dealt-in by the player at the seat `3` (席`3`から席`1`への放銃) |
| `10`  | Win of the player at the seat `2` by dealt-in by the player at the seat `0` (席`0`から席`2`への放銃) |
| `11`  | Win of the player at the seat `2` by dealt-in by the player at the seat `1` (席`1`から席`2`への放銃) |
| `12`  | Win of the player at the seat `2` by dealt-in by the player at the seat `3` (席`3`から席`2`への放銃) |
| `13`  | Win of the player at the seat `3` by dealt-in by the player at the seat `0` (席`0`から席`3`への放銃) |
| `14`  | Win of the player at the seat `3` by dealt-in by the player at the seat `1` (席`1`から席`3`への放銃) |
| `15`  | Win of the player at the seat `3` by dealt-in by the player at the seat `2` (席`2`から席`3`への放銃) |
| `16`  | No left tile without any ready hand of the player at the seat `0` (席`0`の不聴を伴う荒牌平局)        |
| `17`  | No left tile with a ready hand of the player at the seat `0` (席`0`の聴牌を伴う荒牌平局)             |
| `18`  | No left tile with Liuju Manguan (流し満貫) by the player at the seat `0`                             |
| `19`  | No left tile without any ready hand of the player at the seat `1` (席`1`の不聴を伴う荒牌平局)        |
| `20`  | No left tile with a ready hand of the player at the seat `1` (席`1`の聴牌を伴う荒牌平局)             |
| `21`  | No left tile with Liuju Manguan (流し満貫) by the player at the seat `1`                             |
| `22`  | No left tile without any ready hand of the player at the seat `2` (席`2`の不聴を伴う荒牌平局)        |
| `23`  | No left tile with a ready hand of the player at the seat `2` (席`2`の聴牌を伴う荒牌平局)             |
| `24`  | No left tile with Liuju Manguan (流し満貫) by the player at the seat `2`                             |
| `25`  | No left tile without any ready hand of the player at the seat `3` (席`3`の不聴を伴う荒牌平局)        |
| `26`  | No left tile with a ready hand of the player at the seat `3` (席`3`の聴牌を伴う荒牌平局)             |
| `27`  | No left tile with Liuju Manguan (流し満貫) by the player at the seat `3`                             |
| `28`  | Interruption of the game                                                                             |
| `29`  | &lt;PADDING&gt; (does not appear in annotation)                                                      |

### 7th Field: Results

The 7th field represents the result of the round where the decision-making point appears and the result of the game. This field consists of exactly 14 elements.

| Element Index  | Explanation                                            |
|----------------|--------------------------------------------------------|
|  0             | Round delta of the score of the player at the seat `0` |
|  1             | Round delta of the score of the player at the seat `1` |
|  2             | Round delta of the score of the player at the seat `2` |
|  3             | Round delta of the score of the player at the seat `3` |
|  4             | End-of-round number of counter sticks                  |
|  5             | End-of-round number of riichi deposits                 |
|  6             | End-of-round score of the player at the seat `0`       |
|  7             | End-of-round score of the player at the seat `1`       |
|  8             | End-of-round score of the player at the seat `2`       |
|  9             | End-of-round score of the player at the seat `3`       |
| 10             | End-of-game score of the player at the seat `0`        |
| 11             | End-of-game score of the player at the seat `1`        |
| 12             | End-of-game score of the player at the seat `2`        |
| 13             | End-of-game score of the player at the seat `3`        |

## Training Data Format for Offline Reinforcement Learning (Offline RL)

Roughly speaking, the _training data format for offline reinforcement learning_ consists of a set of triplets (*s*, *a*, *s*') or (*s*, *a*, *o*), which represent state transitions from a decision-making point to either the next consecutive decision-making point or the "terminal state" of the game.

In the former, (*s*, *a*, *s*'), *s* and *s*' represent the situation at two consecutive decision-making points as seen from one player's perspective. From this, *s* is not the last decison-making point of each game for any given player. *a* represents the action taken by the player at *s*. In other words, (*s*, *a*, *s*') represents a state transition from *s* to *s*', from the perspective of one player.

In the latter, (*s*, *a*, *o*), *s* represents the situation at the last decision-making point from the perspective of a player in each game. Note that (*s*, *a*, *o*) represents the last decision-making point "from the perspective of a player", so there exist four (*s*, *a*, *o*) in each game of a 4-player mahjong. *a* represents the action taken by the player at *s*. In other words, (*s*, *a*) represents a state transition from *s* to the "terminal state" of each game, where *a* is the last action taken by the player in that game. *o* is the result of the game.

Let me describe this format in more detail. The annotation of a state transition from a decision-making point to the next consecutive decision-making point or the terminal state of the game is represented by one text line. Each line is tab-separated into either 10, 12, or 8 fields, and each field is in turn comma-separated into elements. Lines with 10 tab-separated fields are annotations of state transitions from a decision-making point to the next consecutive decision-making point. In these cases, the former decision-making point is not the last one for a player in a round. Lines with 12 tab-separated fields are annotations of state transitions from the last decision-making point for a player in a round to the next consecutive (and thus beginning-of-round) decision-making point. Lines with 8 tab-separated fields are annotations of state transitions from the last decision-making point for a player in a game to the terminal state of the game.

### Format for Lines with 10 Tab-Separated Fields

This format represents the transition between two consecutive states from the perspective of a player, where the former state is not the player's final state in any round.

#### 0th Field: Game UUID

The 0th field consists of the game UUID, which uniquely identifies the game in which the transition appears. This field is for debugging purposes only and is not used for training at all.

#### 1st Field: Sparse Features of Former State

The 1st field consists of the [sparse features](#sparse-features) of the former state.

#### 2nd Field: Numeric Features of Former State

The 2nd field consists of the [numeric features](#numeric-features) of the former state.

#### 3rd Field: Progression Features of Former State

The 3rd field consists of the [progression features](#progression-features) of the former state.

#### 4th Field: Candidate Features of Former State

The 4th field consists of the [candidate features](#candidate-features) of the former state.

#### 5th Field: Actual Action Taken at Former State

The 5th field indicates the actual action chosen by the player at the former state. This field is the index to one of the possible actions enumerated in the 4th field.

#### 6th Field: Sparse Features of Latter State

The 6th field consists of the [sparse features](#sparse-features) of the latter state.

#### 7th Field: Numeric Features of Latter State

The 7th field consists of the [numeric features](#numeric-features) of the latter state.

#### 8th Field: Progression Features of Latter State

The 8th field consists of the [progression features](#progression-features) of the latter state.

#### 9th Field: Candidate Features of Latter State

The 9th field consists of the [candidate features](#candidate-features) of the latter state.

### Format for Lines with 12 Tab-Separated Fields

This format represents the transition between two consecutive states from the perspective of a player, where the former state is the player's final state in a round but not at the end of a game. In addition to the fields explained in the [Format for Lines with 10 Tab-Separated Fields](#format-for-lines-with-10-tab-separated-fields) section, the following two fields are appened.

#### 10th Field: Round Summary

The 10th field indicates the summary of the round where the transition appears. The meaning of the elements in this field is identical to that in the [6th Field: Round Summary](#6th-field-round-summary) section.

#### 11th Field: Round Result

The 11th field represents the result of the round where the transition appears. This field consists of exactly 10 elements.

| Element Index  | Explanation                                            |
|----------------|--------------------------------------------------------|
|  0             | Round delta of the score of the player at the seat `0` |
|  1             | Round delta of the score of the player at the seat `1` |
|  2             | Round delta of the score of the player at the seat `2` |
|  3             | Round delta of the score of the player at the seat `3` |
|  4             | End-of-round number of counter sticks                  |
|  5             | End-of-round number of riichi deposits                 |
|  6             | End-of-round score of the player at the seat `0`       |
|  7             | End-of-round score of the player at the seat `1`       |
|  8             | End-of-round score of the player at the seat `2`       |
|  9             | End-of-round score of the player at the seat `3`       |

### Format for Lines with 8 Tab-Separated Fields

This format represents the transition from the player's end-of-game state to the "terminal" state. The first six fields (from the 0th field to the 5th field) are identical to the first six fields of [Format for Lines with 10 Tab-Separated Fields](#format-for-lines-with-10-tab-separated-fields). The remaining two fields are as follows.

#### 6th Field: Round Summary

The 6th field indicates the summary of the round where the transition appears. The meaning of the elements in this field is identical to that in the [6th Field: Round Summary](#6th-field-round-summary) section.

#### 7th Field: Results

The 7th field represents the results of the round and the game where the transition appears. The meaning of the element in this field is identical to that in the [7th Field: Results](#7th-field-results) section.

> [!note]
> In most cases, the elements from the 6th to the 9th (each player's score after settlement in the round where a player's final action in the game occurred) agrees with those from the 10th to the 13th (each player's score after settlement at the end of a game). However, there are very rare cases where it does not hold. A typical example is when a game ends without a player having any turn in the final round. In this case, the player's last action in the game is not in the final round of the game, so the elements from the 6th to the 9th and those from the 10th to the 13th will differ. To cover this exceptional case, this field has the elements from the 10th to 13th.

## Training Data Format for Round

### 0th Column: Game UUID

### 1st Column: Sparse Features

The 1st column consists of *sparse features*. All the elements in this column are an non-negative integer. These integers are used as indices for embeddings, which are finally used as a part of inputs to models. The meaning of each integer is as follows.

| Title                                                    | Value                                                | Note                            |
|----------------------------------------------------------|------------------------------------------------------|---------------------------------|
| Room                                                     | `0`: Bronze Room (銅の間)<br/>`1`: Silver Room (銀の間)<br/>`2`: Gold Room (金の間)<br/>`3`: Jade Room (玉の間)<br/>`4`: Throne Room (王座の間) ||
| Game Style                                               | `5`: quarter-length game (dong feng zhan, 東風戦)<br/>`6`: half-length game (ban zhuang zhan, 半荘戦) ||
| Grade of the player at the seat `0`                      | `7` ~ `22`                                           | `7 + grade`                     |
| Grade of the player at the seat `1`                      | `23` ~ `38`                                          | `23 + grade`                    |
| Grade of the player at the seat `2`                      | `39` ~ `54`                                          | `39 + grade`                    |
| Grade of the player at the seat `3`                      | `55` ~ `70`                                          | `55 + grade`                    |
| Game Wind (Chang, 場)                                    | `71`: East (東場)<br/>`72`: South (南場)<br/>`73`: West (西場) |                        |
| Round (Ju, 局)                                           | `74` ~ `77`                                          | `74 + round`                    |

### 2nd Column: Numeric Features

The 2nd column consists of *numeric features*. This field consists of exactly 6 elements. The numbers in this column are all at the very beginning of the round. These features are numerically meaningful and directly used as a part of inputs to models. The meaning of each element is as follows.

| Element Index  | Explanation                                                       |
|----------------|-------------------------------------------------------------------|
| 0              | The beginning-of-round number of counter sticks (ben chang, 本場) |
| 1              | The number of riichi deposits (供託本数)                           |
| 2              | The beginning-of-round score of the player at the seat `0`        |
| 3              | The beginning-of-round score of the player at the seat `1`        |
| 4              | The beginning-of-round score of the player at the seat `2`        |
| 5              | The beginning-of-round score of the player at the seat `3`        |

### 3rd Column: Result

| Element Index | Explanation                                         |
|---------------|-----------------------------------------------------|
| 0             | The round score delta of the player at the seat `0` |
| 1             | The round score delta of the player at the seat `1` |
| 2             | The round score delta of the player at the seat `2` |
| 3             | The round score delta of the player at the seat `3` |
| 4             | The end-of-game score of the player at the seat `0` |
| 5             | The end-of-game score of the player at the seat `1` |
| 6             | The end-of-game score of the player at the seat `2` |
| 7             | The end-of-game score of the player at the seat `3` |

# Notes on Training Data

All the learning programs in this project assume that training data may be very huge. This includes the possibility that the training data will not fit in main memory (not GPU memory) or even on disk. Therefore, the learning programs do not put whole the training data into memory at the start time, but access the training data sequentially from the beginning as needed. This way, the learning programs consume very little main memory, no matter how large training data is. The learning programs also support the case where training data is compressed using gzip or bzip2. If the file name of training data ends with ".gz" or ".bz2", the learning programs automatically decompress the training data as they read it.

On the other hand, there is a downside to always accessing training data sequentially from the beginning, i.e., users need to shuffle training data before inputting them to a learning program. In particular, it is strongly discouraged to input annotated data created by [annotate](https://github.com/Cryolite/kanachan/tree/main/src/annotation) into learning programs without shuffling. This is because, in annotated data created using [annotate](https://github.com/Cryolite/kanachan/tree/main/src/annotation), the annotations for each round are clustered together in a certain part of training data, and it is quite likely for very similar training samples to appear in a certain mini-batch of training. In general, training samples in machine learning are assumed to be independent and identically distributed (i.i.d.), and it is best to avoid such a bias in training samples.
