The following section describes the conventions commonly used in the annotation formats (training data).

# Seat

Each player, of course there are four players in a 4-player mahjong game, is distinguished by the notion of "seat". The 0th seat is the dealer (zhuang jia, 荘家) at the start of a game, also known as the qi jia (起家). The 1st seat is the right next to the 0th seat, or xia jia of qi jia (起家の下家) in other words. The 2nd seat is the one across from the 0th seat, or dui mian of qi jia (起家の対面) in other words. The 3rd seat is the left next to the 0th seat, or shang jia of qi jia (起家の上家) in other words.

| Seat | Meaning                           |
|------|-----------------------------------|
| `0`  | the dealer at the start of a game |
| `1`  | the right next to the 0th seat    |
| `2`  | the one across from the 0th seat  |
| `3`  | the left next to the 0th seat     |

# Relative Seat (Relseat)

There are cases where it is necessary to represent the relative positions of two players. For example, complete information about a pon (peng, 碰, ポン) includes details about who melds the pon and who discards the melded tile. In such cases, one piece of information is represented by a seat index, and the other is represented by the position relative to the former.

| Relseat | Meaning                                         |
|---------|-------------------------------------------------|
| `0`     | the player right next to the player of interest |
| `1`     | the player across from the player of interest   |
| `2`     | the player left next to the player of interest  |

# Tile

The type of a tile is represented by an integer from `0` to `36`, inclusive.

| Tile    | Value       |
|---------|-------------|
| 0m ~ 9m |  `0` ~  `9` |
| 0p ~ 9p | `10` ~ `19` |
| 0s ~ 9s | `20` ~ `29` |
| 1z ~ 7z | `30` ~ `36` |

# Tile'

There is no need to distinguish between black and red tiles of certain kinds to indicate a type of closed kan (an gang, 暗槓). In such a case, the 34 types of tiles excluding red ones are represented by integers from `0` to `33`, inclusive.

| Tile    | Value       |
|---------|-------------|
| 1m ~ 9m |  `0` ~  `8` |
| 1p ~ 9p |  `9` ~ `17` |
| 1s ~ 9s | `18` ~ `26` |
| 1z ~ 7z | `27` ~ `33` |

# Grade

The grade (段位) is represented by integers from `0` to `15`, inclusive.

| Grade             | Value       |
|-------------------|-------------|
| Novice (初心) 1~3 |  `0` ~  `2` |
| Adept (雀士) 1~3  |  `3` ~  `5` |
| Expert (雀傑) 1~3 |  `6` ~  `8` |
| Master (雀豪) 1~3 |  `9` ~ `11` |
| Saint (雀聖) 1~3  | `12` ~ `14` |
| Celestial (魂天)  | `15`        |

### Chii (Chi, 吃, チー)

Chiis are represented by integers from `0` to `89`, inclusive.

| Value       | Chi (The last element represents the discarded tile) |
|-------------|------------------------------------------------------|
| `0`         | (2m, 3m, 1m)                                         |
| `1`         | (1m, 3m, 2m)                                         |
| `2`         | (3m, 4m, 2m)                                         |
| `3`         | (1m, 2m, 3m)                                         |
| `4`         | (2m, 4m, 3m)                                         |
| `5`         | (4m, 5m, 3m)                                         |
| `6`         | (4m, 0m, 3m)                                         |
| `7`         | (2m, 3m, 4m)                                         |
| `8`         | (3m, 5m, 4m)                                         |
| `9`         | (3m, 0m, 4m)                                         |
| `10`        | (5m, 6m, 4m)                                         |
| `11`        | (0m, 6m, 4m)                                         |
| `12`        | (3m, 4m, 5m)                                         |
| `13`        | (3m, 4m, 0m)                                         |
| `14`        | (4m, 6m, 5m)                                         |
| `15`        | (4m, 6m, 0m)                                         |
| `16`        | (6m, 7m, 5m)                                         |
| `17`        | (6m, 7m, 0m)                                         |
| `18`        | (4m, 5m, 6m)                                         |
| `19`        | (4m, 0m, 6m)                                         |
| `20`        | (5m, 7m, 6m)                                         |
| `21`        | (0m, 7m, 6m)                                         |
| `22`        | (7m, 8m, 6m)                                         |
| `23`        | (5m, 6m, 7m)                                         |
| `24`        | (0m, 6m, 7m)                                         |
| `25`        | (6m, 8m, 7m)                                         |
| `26`        | (8m, 9m, 7m)                                         |
| `27`        | (6m, 7m, 8m)                                         |
| `28`        | (7m, 9m, 8m)                                         |
| `29`        | (7m, 8m, 9m)                                         |
| `30` ~ `59` | Likewise for Circle tiles (筒子)                     |
| `60` ~ `89` | Likewise for Bamboo tiles (索子)                     |

# Pon (Peng, 碰, ポン)

Pons are represented by integers from `0` to `39`, inclusive.

| Value | Peng (The last element represents the discarded tile) |
|-------|-------------------------------------------------------|
| `0`   | (1m, 1m, 1m)                                          |
| `1`   | (2m, 2m, 2m)                                          |
| `2`   | (3m, 3m, 3m)                                          |
| `3`   | (4m, 4m, 4m)                                          |
| `4`   | (5m, 5m, 5m)                                          |
| `5`   | (0m, 5m, 5m)                                          |
| `6`   | (5m, 5m, 0m)                                          |
| `7`   | (6m, 6m, 6m)                                          |
| `8`   | (7m, 7m, 7m)                                          |
| `9`   | (8m, 8m, 8m)                                          |
| `10`  | (9m, 9m, 9m)                                          |
| `11`  | (1p, 1p, 1p)                                          |
| `12`  | (2p, 2p, 2p)                                          |
| `13`  | (3p, 3p, 3p)                                          |
| `14`  | (4p, 4p, 4p)                                          |
| `15`  | (5p, 5p, 5p)                                          |
| `16`  | (0p, 5p, 5p)                                          |
| `17`  | (5p, 5p, 0p)                                          |
| `18`  | (6p, 6p, 6p)                                          |
| `19`  | (7p, 7p, 7p)                                          |
| `20`  | (8p, 8p, 8p)                                          |
| `21`  | (9p, 9p, 9p)                                          |
| `22`  | (1s, 1s, 1s)                                          |
| `23`  | (2s, 2s, 2s)                                          |
| `24`  | (3s, 3s, 3s)                                          |
| `25`  | (4s, 4s, 4s)                                          |
| `26`  | (5s, 5s, 5s)                                          |
| `27`  | (0s, 5s, 5s)                                          |
| `28`  | (5s, 5s, 0s)                                          |
| `29`  | (6s, 6s, 6s)                                          |
| `30`  | (7s, 7s, 7s)                                          |
| `31`  | (8s, 8s, 8s)                                          |
| `32`  | (9s, 9s, 9s)                                          |
| `33`  | (1z, 1z, 1z)                                          |
| `34`  | (2z, 2z, 2z)                                          |
| `35`  | (3z, 3z, 3z)                                          |
| `36`  | (4z, 4z, 4z)                                          |
| `37`  | (5z, 5z, 5z)                                          |
| `38`  | (6z, 6z, 6z)                                          |
| `39`  | (7z, 7z, 7z)                                          |
