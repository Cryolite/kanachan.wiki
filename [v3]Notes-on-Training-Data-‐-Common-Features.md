# Categorical Features

All categorical features are an non-negative integers. The meaning of each integer is as follows.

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
| Second 1p                                | 375   |
| ..... (Likewise for Circle tiles (筒子)) | ...   |
| Fourth 9p                                | 408   |
| Red 5s                                   | 409   |
| First 1s                                 | 410   |
| Second 1s                                | 411   |
| ..... (Likewise for Bamboo tiles (索子)) | ...   |
| Fourth 9s                                | 446   |
| First East                               | 445   |
| Second East                              | 446   |
| Third East                               | 447   |
| Fourth East                              | 448   |
| First South                              | 449   |
| Second South                             | 450   |
| .....                                    | ...   |
| Fourth North                             | 460   |
| First White Dragon (白)                  | 461   |
| Second White Dragon                      | 462   |
| .....                                    | ...   |
| Fourth Red Dragon (中)                   | 472   |

# Numeric Features

All numeric features are an non-negative integers. The meaning of each integer is as follows.

| Element Index | Explanation                                                                                                             |
|---------------|-------------------------------------------------------------------------------------------------------------------------|
| 0             | The number of counter sticks (ben chang, 本場)                                                                          |
| 1             | The number of riichi deposits (供託本数)                                                                                 |
| 2             | The score of the player of interest                                                                                     |
| 3             | The score of the player of interest’s shimocha, i.e., the player immediately after the player of interest in turn order |
| 4             | The score of the player of interest’s toimen, i.e., the player seated opposite the player of interest                   |
| 5             | The score of the player of interest's kamicha, i.e., the player immediately before the player of interest in turn order |

Note that the scores are ordered not by seat order, but counterclockwise starting from the player of interest in the annotation.

# History Features

All history features are a 5-tuple of non-negative integers separated by hyphens, i.e., `ACTOR-TYPE-TSUMOGIRI-RIICHI-FROM`. These represent the sequence of discards and meldings made from the start of each round to the state in question, arranged in the order they occurred. The meaning of each 5-tuple is as follows.

| Title                  | Values          | Note                                      |
|------------------------|-----------------|-------------------------------------------|
| Begging of Round       | `4-0-2-2-4`     | Always starts with this feature           |
| Tile Discard (打牌)    | `ACTOR-TYPE-TSUMOGIRI-RIICHI-4` | `TYPE = 1 + TILE`<br/>`TSUMOGIRI = 0`: hand discard (tedashi)<br/>`TSUMOGIRI = 1`: draw discard (tsumogiri)<br/>`RIICHI = 0`: w/o riichi declaration<br/>`RIICHI = 1`: w/ riichi declaration |
| Chii (Chi, チー, 吃)   | `ACTOR-TYPE-2-2-FROM`   | `TYPE = 38 + CHII` |
| Pon (peng, ポン, 碰)   | `ACTOR-TYPE-2-2-FROM`  | `TYPE = 128 + PON`  |
| Daiminkan (open kan, 大明槓)  | `ACTOR-TYPE-2-2-FROM` | `TYPE = 168 + TILE`<br/>`TILE` is the discarded tile. |
| Ankan (concealed kan, 暗槓)         | `ACTOR-TYPE-2-2-4` | `TYPE = 205 + TILE'` |
| Kakan (added kan, 加槓)        | `ACTOR-TYPE-2-2-4` | `TYPE = 239 + TILE`<br/>`TILE` is the tile newly added to the existing pon. |
| &lt;PADDING&gt;        | `4-276-2-2-4` | (used for padding) |

Here, `ACTOR` has the following meaning.

| Value | Meaning                                                                                                    |
|-------|------------------------------------------------------------------------------------------------------------|
| 0     | The player of interest                                                                                     |
| 1     | The player of interest’s shimocha, i.e., the player immediately after the player of interest in turn order |
| 2     | The player of interest’s toimen, i.e., the player seated opposite the player of interest                   |
| 3     | The player of interest's kamicha, i.e., the player immediately before the player of interest in turn order |
| 4     | N/A (only used for "Beginning of Round" and padding)                                                       |

In addition, `FROM` has the following meaning.

| Value | Meaning                                                                                                    |
|-------|------------------------------------------------------------------------------------------------------------|
| 0     | The player of interest                                                                                     |
| 1     | The player of interest’s shimocha, i.e., the player immediately after the player of interest in turn order |
| 2     | The player of interest’s toimen, i.e., the player seated opposite the player of interest                   |
| 3     | The player of interest's kamicha, i.e., the player immediately before the player of interest in turn order |
| 4     | N/A (used for events other than melds, i.e., events for which the concept of "from whom" does not exist)   |

# Candidate Features

All candidate features (or simply candidates) are a 4-tuple of non-negative integers separated by hyphens, i.e., `TYPE-TSUMOGIRI-RIICHI-FROM`. The meaning of each 4-tuple is as follows.

| Type of Actions              | Value         | Note                                                                      |
|------------------------------|---------------|---------------------------------------------------------------------------|
| Tile Discard                 | `TYPE-TSUMOGIRI-RIICHI-3`   | `TYPE = TILE`<br/>`TSUMOGIRI = 0`: hand discard (tedashi)<br/>`TSUMOGIRI = 1`: draw discard (tsumogiri)<br/>`RIICHI = 0`: w/o riichi declaration<br/>`RIICHI = 1`: w/ riichi declaration |
| Ankan (concealed kan, 暗槓)               | `TYPE-2-2-3`  | `TYPE = 37 + TILE'`                                                        |
| Kakan (added kan, 加槓)              | `TYPE-2-2-3`  | `TYPE = 71 + TILE`<br/>`TILE` is the tile newly added to an existing peng. |
| Win by Self-draw (自摸和)             | `108-2-2-3`   |                                                                            |
| Kyuushu Kyuuhai (abortive draw by nine terminals and honors, 九種九牌) | `109-2-2-3`   |                                                                            |
| Skip                         | `110-2-2-3`   |                                                                           |
| Chii (chi, チー, 吃)         | `TYPE-2-2-2`  | `TYPE = 111 + CHII`                                                        |
| Pon (peng, ポン, 碰)         | `TYPE-2-2-FROM` | `TYPE = 201 + PON`                                                       |
| Daiminkan (open kan, 大明槓)        | `TYPE-2-2-FROM` | `TYPE = 241 + TILE`<br/>`TILE` is the discarded tile.                    |
| Win on Discard (ron, 栄和)                  | `278-2-2-FROM` |                                                                           |
| &lt;PADDING&gt;              | `279-2-2-3` | (used for padding)                                                        |

In addition, `FROM` has the following meaning.

| Value | Meaning                                                                                                    |
|-------|------------------------------------------------------------------------------------------------------------|
| 0     | The player of interest’s shimocha, i.e., the player immediately after the player of interest in turn order |
| 1     | The player of interest’s toimen, i.e., the player seated opposite the player of interest                   |
| 2     | The player of interest's kamicha, i.e., the player immediately before the player of interest in turn order |
| 3     | N/A (used for events other than melds, i.e., events for which the concept of "from whom" does not exist)   |
