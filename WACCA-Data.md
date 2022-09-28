**For a more programmatic description of the format, please check out the [WACCA Data JSON Schema](https://w.yello.ooo/wacca_data.schema.json) here.**

# `player`

* **`id`: Aime ID of the player**
* **`name`: Chosen display name**
* `icon`: Player [Icon ID]()
* `color`: Player [Console Color ID]()
* `plate`: Player [Plate ID]()
* `navigator`: Player [Navigator ID]()
* `title`: Player title as a string
* `level`: Player level
* `emblem`: Player stage emblem
  * `stage`: Highest stage up passed, range 1-14
  * `type`: Type of stage up

    **Value**|**Type**
    :-----:|:-----:
    1|Standard
    2|Silver
    3|Gold
* `rate`: Player rate
* `points`: Player points, maximum 99999
* `lifetimePoints`: Historical points earned, even points over max points
* `usedPoints`: Historical spent points
* `exTickets`: Amount of EX Tickets owned, max 10
* `missionStage`: Player BINGO level

## Modular Fields

These may be omitted from a dump file if empty/not applicable.

* [`songs`](#songs)
* [`recents`](#recents)
* [`favorites`](#favorites)
* [`settings`](#settings)
* [`friends`](#friends)
* [`trophies`](#trophies)
* [`stages`](#stages)
* [`titles`](#titles)
* [`icons`](#icons)
* [`plates`](#plates)
* [`navigators`](#navigators)
* [`unlocks`](#unlocks)
* [`totalHighScore`](#totalHighScore)
* [`gates`](#gates)
* [`boxes`](#boxes)


***

## `songs`

An array of all song in the player's region.

* **`id`: [Song ID]()**
* `playCount`: Total play count over all difficulties
* `difficulties`: An array of difficulty objects, ordered from easy to hard, min 3, max 4
  * `score`: The score achieved on the difficulty
  * `rating`: The [rating](#song-rating) achieved on the difficulty
  * `achieve`: The [clear mark](#song-achieve) achieved on the difficulty
  * `playCount`: The play count of this difficulty
  * `leaderboard`: The player's leaderboard placement on this difficulty, 0 if not applicable

## `recents`

An array of up to 50 of a player's most recent plays.

* **`id`: [Song ID]()**
* **`difficulty`: The difficulty of the song as an integer**
* **`score`: The score achieved on this play**
* `timestamp`: A UTC-normalized timestamp of the time the play was set, in either ISO8601 or Unix timestamp format
* `newRecord`: If this play was a new record at the time
* `maxCombo`: The max combo achieved on this play
* `judgements`: An array of 4 numbers, representing the amount of Marvelous, Great, Good and Miss judgements on this play
* `timings`: An array of 2 numbers, representing the amount of Fast and Slow timings on this play
* `rating`: The [rating](#song-rating) achieved on this play
* `achieve`: The [clear mark](#song-achieve) achieved on this play

***

### Song Rating

**Value**|**Rating**
:-----:|:-----:
1|D
2|C
3|B
4|A
5|AA
6|AAA
7|S
8|SS
9|SSS
10|Master
11|S+
12|SS+
13|SSS+

### Song Achieve

**Value**|**Achieve**
:-----:|:-----:
1|Clear
2|Missless
3|Full Combo
4|All Marvelous