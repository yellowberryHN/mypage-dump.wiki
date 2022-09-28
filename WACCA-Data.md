**For a more programmatic description of the format, please check out the [WACCA Data JSON Schema](https://w.yello.ooo/wacca_data.schema.json) here.**

## `player`

* `id`: Aime ID of the player
* `name`: Chosen display name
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

### Optional Fields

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

**WIP 🚧**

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