# Common Conventions

See [[v3]Notes on Training Data ‐ Common Conventions](https://github.com/Cryolite/kanachan/wiki/%5Bv3%5DNotes-on-Training-Data-%E2%80%90-Common-Conventions).

# Annotation Format

### UUID

### Sparse (Categorical) Features

See [[v3]Notes on Training Data ‐ Common Features](https://github.com/Cryolite/kanachan/wiki/%5Bv3%5DNotes-on-Training-Data-%E2%80%90-Common-Features#sparse-categorical-features).

### Numeric Features

See [[v3]Notes on Training Data ‐ Common Features](https://github.com/Cryolite/kanachan/wiki/%5Bv3%5DNotes-on-Training-Data-%E2%80%90-Common-Features#numeric-features).

### Progression (Sequential) Features

See [[v3]Notes on Training Data ‐ Common Features](https://github.com/Cryolite/kanachan/wiki/%5Bv3%5DNotes-on-Training-Data-%E2%80%90-Common-Features#progression-sequential-features).

### Action Feature

| Title                       | Values                | Note                |
|-----------------------------|-----------------------|---------------------|
| Tile Discard (打牌)         | `TYPE-MOQIE-RIICHI-3` | `TYPE = TILE`       |
| An Gang (暗槓)              | `TYPE-2-2-3`          | `TYPE = 37 + TILE'` |
| Jia Gang (加槓)             | `TYPE-2-2-3`          | `TYPE = 71 + TILE`  |
| Zimo Hu (自摸和)            | `108-2-2-3`           |                     |
| Jiu Zhong Jiu Pai (九種九牌) | `109-2-2-3`           |                     |
| Skip                        | `110-2-2-3`           |                     |
| Chii                        | `TYPE-2-2-2`          | `TYPE = 111 + CHII` |
| Pon                         | `TYPE-2-2-FROM`       | `TYPE = 201 + PON`  |
| Da Ming Gang (大明槓)        | `TYPE-2-2-FROM`       | `TYPE = 241 + TILE` |
| Rong                        | `278-2-2-FROM`        |                     |
| &lt;SENTINEL&gt;            | `279-2-2-3`           |                     |

### Future Features

| Title                               | Values                      | Note                 |
|-------------------------------------|-----------------------------|----------------------|
| Beginning of Future                 | `3-0-2-2-4`                 |                      |
| Tile Discard                        | `ACTOR-TYPE-MOQIE-RIICHI-4` | `TYPE = 1 + TILE`    |
| Chii                                | `ACTOR-TYPE-2-2-FROM`       | `TYPE = 38 + CHII`   |
| Pon                                 | `ACTOR-TYPE-2-2-FROM`       | `TYPE = 128 + PON`   |
| Da Ming Gang                        | `ACTOR-TYPE-2-2-FROM`       | `TYPE = 168 + TILE`  |
| An Gang                             | `ACTOR-TYPE-2-2-4`          | `TYPE = 205 + TILE'` |
| Jia Gang                            | `ACTOR-TYPE-2-2-4`          | `TYPE = 239 + TILE`  |
| Tile Draw by the Player of Interest | `3-TYPE-2-2-4`              | `TYPE = 276 + TILE`  |
| Next Dora Indicator Reveal          | `3-TYPE-2-2-4`              | `TYPE = 313 + TILE`  |
| &lt;PADDING&gt;                     | `3-350-2-2-4`               |                      |

### Labels

| Title                               | Value                             | Note                                                |
|-------------------------------------|-----------------------------------|-----------------------------------------------------|
| Tile Discard | `74 * RIICHI + 37 * MOQIE + TILE` | `RIICHI = 0`: w/o riichi declaration<br/>`RIICHI = 1`: w/ riichi declaration<br/>`MOQIE = 0`: hand discard (tedashi)<br/>`MOQIE = 1`: draw discard (tsumogiri) |
| Chii                                | `148 + CHII`                      |                                                     |
| Pon                                 | `238 + 40 * RELSEAT + PON`        |                                                     |
| Da Ming Gang                        | `358 + 37 * RELSEAT + TILE`       | `TILE` is the discarded tile.                       |
| An Gang                             | `469 + TILE'`                     |                                                     |
| Jia Gang                            | `503 + TILE`                      | `TILE` is the tile newly added to the existing pon. |
| Tile Draw by the Player of Interest | `540 + TILE`                      |                                                     |
| Next Dora Indicator Reveal          | `577 + TILE`                      |                                                     |
| Next Turn of the Player of Interest | `614`                             |                                                     |
| End of Round - Zimo Hu              | `615`                             |                                                     |
| End of Round - Rong                 | `616 + RELSEAT`                   |                                                     |
| End of Round - Abortive Draw        | `619`                             |                                                     |
| Exhaustive Draw                     | `620`                             |                                                     |
| &lt;PADDING&gt;                     | `621`                             |                                                     |

### Round Summary

| Field Index | Explanation                                                |
|-------------|------------------------------------------------------------|
| 0           | The beginning-of-round score of the player at the seat `0` |
| 1           | The beginning-of-round score of the player at the seat `1` |
| 2           | The beginning-of-round score of the player at the seat `2` |
| 3           | The beginning-of-round score of the player at the seat `3` |
| 4           | The end-of-round number of counter sticks (本場)           |
| 5           | The end-of-round number of riichi deposits (供託本数)       |
| 6           | The end-of-round score of the player at the seat `0`       |
| 7           | The end-of-round score of the player at the seat `1`       |
| 8           | The end-of-round score of the player at the seat `2`       |
| 9           | The end-of-round score of the player at the seat `3`       |
