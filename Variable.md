# Variable

Characters enclosed by "{" and "}" are recognized as variables and will be replaced.  
examples: `{target}`, `{item}`

## Operator

Some variables can be calculated using `+`, `-`, `*`, and `/`.  
operator priority: `* /` > `+ -` > `>`.   
examples: `{number1 + number2}`, `{number * 10}`, `{target.name * 2}`, `{server.players > it.hand}`

### \>operator

`>` is used to apply the right-hand expression to the elements of the left-hand list variable.  
When the right-hand side expression is executed, each element of the list is added as a variable named `it`.    
Usage example:  
**Create a list of names of items that players on the server have in their hands**
`{server.players > it.hand > it.name}`  
**Create a list of the stats of creatures on the server multiplied by 10**
`{server.livings > it.health * 10}`  

Translated with www.DeepL.com/Translator (free version)

## Property (index)

You can specify the property by separating the variable names with a period like `{aiueo.oo}`.  
examples: `{list.0}`, `{target.name}`, `{target.item.id}`

## Method

You can execute a method by adding `.` and `methodname()` after the variable name like `{aiueo.oo()}`.  
(It is also used to distinguish properties from those of variables whose properties change dynamically.)  
examples: `{list.count()}`, `{aieuo.aie(a, 10)}`

## Variable type

### string

| operator | right | description | result |
| ---- | ---- | ---- | ---- |
| + | [string](#string) | join strings | [string](#string) |
| - | [string](#string) | delete a string | [string](#string) |
| * | [number](#number) | repeat a string | [string](#string) |

<details>
<summary>methods</summary>

> #### length
> 文字列の長さを取得する  
> examples: `{str.length()}`
>
> |arguments | description | type |
> | ---- | ---- | ---- |
> | return value | 文字列の長さ | [number](#number) |

> #### toLowerCase
> Make a string lowercase  
> examples: `{str.toLowerCase()}`
>
> |arguments | description | type |
> | ---- | ---- | ---- |
> | return value | lowercased string | [string](#string) |

> #### toUpperCase
> Make a string uppercase  
> examples: `{str.toUpperCase()}`
>
> |arguments | description | type |
> | ---- | ---- | ---- |
> | return value | uppercased string | [string](#string) |

> #### substring
> Return part of a string  
> examples: `{str.substring(1, 5)}`
>
> |arguments | description | type |
> | ---- | ---- | ---- |
> | start | index to start | [number](#number) |
> | length | length of part of a string | [number](#number) |
> | return value | extracted part of string | [string](#string) |

</details>

### number

| operator | right | description | result |
| ---- | ---- | ---- | ---- |
| + | [number](#number) | addition | [number](#number) |
| - | [number](#number) | subtraction | [number](#number) |
| * | [number](#number) | multiplication | [number](#number) |
| / | [number](#number) | division | [number](#number) |

### bool

|  演算子  | 右辺の型 | 説明  | 演算後の型 |
| ---- | ---- | ---- | ---- |
|  +  | [bool](#bool) | Logical OR of the left variable and right variable | [bool](#bool) |
|  *  | [bool](#bool) | Logical AND of the left variable and right variable | [bool](#bool) |

### list

|  演算子  | 右辺の型 | 説明  | 演算後の型 |
| ---- | ---- | ---- | ---- |
|  +  | except [list](#list) | Apply + to each element in the list | [number](#number) |
|  -  | except [list](#list) | Apply - to each element in the list | [number](#number) |
|  *  | except [list](#list) | Apply * to each element in the list | [number](#number) |
|  /  | except [list](#list) | Apply / to each element in the list | [number](#number) |

<details>
<summary>methods</summary>

> #### count
> Get the number of elements  
> examples: `{list.count()}`
>
> | arguments | description | type |
> | ---- | ---- | ---- |
> | return value | Number of elements | [number](#number) |

</details>

### map

|  演算子  | 右辺の型 | 説明  | 演算後の型 |
| ---- | ---- | ---- | ---- |
|  +  | except [list](#list) | Apply + to each element in the map | [number](#number) |
|  -  | except [list](#list) | Apply - to each element in the map | [number](#number) |
|  *  | except [list](#list) | Apply * to each element in the map | [number](#number) |
|  /  | except [list](#list) | Apply / to each element in the map | [number](#number) |

<details>
<summary>methods</summary>

> #### count
> Get the number of elements  
> examples: `{list.count()}`
>
> | arguments | description | type |
> | ---- | ---- | ---- |
> | return value | Number of elements | [number](#number) |

</details>

### item

A variable containing item data.  
properties:

| property | description | type |
| ---- | ---- | ---- |
| name | name of item | [string](#string) |
| id | id of item | [number](#number) |
| damage | damage value of item | [number](#number) |
| count | number of items | [number](#number) |
| lore | lore of item | [list [string]](#list) |

### world

A variable containing world data.  
properties:

| property | description | type |
| ---- | ---- | ---- |
| name | name of world | [string](#string) |
| folderName | folder name of world | [string](#string) |
| id | id of world | [number](#number) |
| players | list of players in the world | [list [player]](#list) |
| livings | list of livings in the world | [list [entity]](#list) |
| entities | list of entities in the world | [list [entity]](#list) |

### vector3

A variable containing 3D vector data.  
properties:

| property | description | type |
| ---- | ---- | ---- |
| x | x-coordinate value of the position | [number](#number) |
| y | y-coordinate value of the position | [number](#number) |
| z | z-coordinate value of the position | [number](#number) |
| xyz | x, y and z coordinate value of the position | [string](#string) |

### position

A variable containing position data.  
properties:  
(You can also use all the properties of the [vector3](#vector3).)

| property | description | type |
| ---- | ---- | ---- |
| world | world of the position | [world](#world) |
| position | coordinates | [position](#position) |

### location

A variable containing location data.  
properties:  
(You can also use all the properties of the [vector3](#vector3) and [position](#position).)

| property | description | type |
| ---- | ---- | ---- |
| yaw | angle of the player's body | [number](#number) |
| pitch | angle of the player's head | [number](#number) |

### block

A variable containing block data.  
properties:  
(You can also use all the properties of the [vector3](#vector3) and [position](#position).)

| property | description | type |
| ---- | ---- | ---- |
| name | name of block | [string](#string) |
| id | id of block | [number](#number) |
| damage | damage value of block | [number](#number) |

### entity

A variable containing entity data.  
properties:  
(You can also use all the properties of the [vector3](#vector3) and [position](#position).)

| property | description | type |
| ---- | ---- | ---- |
| id | entity id | [number](#number) |
| nameTag | The name floating above the entity | [string](#string) |
| health | entity's current health | [number](#number) |
| maxHealth | entity's max health | [number](#number) |
| yaw | entity's yaw | [number](#number) |
| pitch | entity's pitch | [number](#number) |
| direction | entity's direction (number, 0=South, 1=West, 2=North, 3=East) | [number](#number) |

### human

A variable containing human data.  
properties:  
(You can also use all the properties of the [vector3](#vector3), [position](#position), and [entity](#entity).)

| property | description | type |
| ---- | ---- | ---- |
| hand | player's hand item | [item](#item) |
| food | player's food level | [number](#number) |
| xp | current total xp of a player | [number](#number) |
| xp_level | xp level of a player | [number](#number) |
| xp_progress | xp progress of a player | [number](#number) |

### player

A variable containing player data.  
properties:  
(You can also use all the properties of the [vector3](#vector3), [position](#position), [entity](#entity), and [human](#human).)

| property | description | type |
| ---- | ---- | ---- |
| name | name of player | [string](#string) |
| display_name | display name of player | [string](#string) |
| ping | ping of player | [number](#number) |
| locale | language that the player is using | [string](#string) |

### event

A variable containing event data.  
properties:

| property | description | type |
| ---- | ---- | ---- |
| name | name of event | [string](#string) |

### server

A variable containing server data.  
properties:

| property | description | type |
| ---- | ---- | ---- |
| name | server name | [string](#string) |
| tick | server tick | [number](#number) |
| default_world | default world | [number](#number) |
| worlds | loaded worlds | [list [world]](#list) |
| players | players in the server | [list [player]](#list) |
| livings | livings in the server | [list [entity]](#list) |
| entities | entities in the server | [list [entity]](#list) |

### config

A variable containing config file data.

### scoreboard

A variable containing scoreboard data.

## default variables

| name | description | type |
| ---- | ---- | ---- |
| server | server | [server](#server) |
| server_name | server name | [string](#string) |
| microtime | current microtime | [number](#number) |
| time | current time | [string](#string) |
| date | current date | [string](#string) |
| default_world | default world name | [string](#string) |
| onlines | names of online players | [list [string]](#list) |
| ops | name of operators | [list [string]](#list) |
| event | event when the recipe executes | [event](#event) |
| target | a player/entity who executed the recipe | [player](#player), [entity](#entity) |

### trigger variables

[Trigger](https://github.com/aieuo/Mineflow/wiki/trigger)