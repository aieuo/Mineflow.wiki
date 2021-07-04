# Variable

`{` と `}`で囲った文字は変数と認識されて置き換えられます。  
例: `{target}`, `{item}`

## Operator

一部の変数では`+`, `-`, `*`, `/`を使用して計算し，結果を展開することができます．  
例: `{number1 + number2}`, `{number * 10}`, `{target.name * 2}`

## Property (index)

`{aiueo.oo}`のように変数名の後に`.`で区切ってプロパティを指定することができます.  
例: `{list.0}`, `{target.name}`, `{target.item.id}`

## Method

`{aiueo.oo()}`のように変数名の後に`.`を付け，`メソッド名()`を書くことで実行できます．  
(プロパティが動的に変化する変数のプロパティと区別するためにも使用されます．)  
例: `{list.count()}`, `{aieuo.aie(a, 10)}`

## Variable type

### string

|  operator  | right | 説明  | 演算後の型 |
| ---- | ---- | ---- | ---- |
|  +  | [string](#string) | 文字列を連結する  | [string](#string) |
|  -  | [string](#string) | 文字列を削除する  | [string](#string) |
|  *  | [number](#number) | 文字列を繰り返す  | [string](#string) |

### number

|  operator  | right | 説明  | 演算後の型 |
| ---- | ---- | ---- | ---- |
|  +  | [number](#number) | 左辺の変数と右辺の変数を足す  | [number](#number) |
|  -  | [number](#number) | 左辺の変数から右辺の変数を引く  | [number](#number) |
|  *  | [number](#number) | 左辺の変数に右辺の変数を掛ける  | [number](#number) |
|  /  | [number](#number) | 左辺の変数を右辺の変数で割る  | [number](#number) |

### bool

### list

methods:

> #### count  
> リストの要素数を取得する  
> 使用例: `{list.count()}`
> 
> |  引数 | 説明  | 型 |
> | ---- | ---- | ---- |
> |  戻り値  | リストの要素数  | [number](#number) |

### map

メソッド一覧:

> #### count  
> マップの要素数を取得する  
> 使用例: `{list.count()}`
> 
> |  引数 | 説明  | 型 |
> | ---- | ---- | ---- |
> |  戻り値  | マップの要素数  | [number](#number) |

### item

アイテムの情報を持っている変数  
プロパティ一覧:

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| name | アイテムの名前  |  [string](#string) |
| id | アイテムのID  |  [number](#number) |
| damage |　アイテムのダメージ値  |  [number](#number) |
| count | アイテムの個数  |  [number](#number) |
| lore | アイテムの説明  |  [list [string]](#list) |

### world

ワールドの情報を持っている変数  
プロパティ一覧:

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| name | ワールド名 | [string](#string) |
| folderName | ワールドのフォルダー名 | [string](#string) |
| id | ワールドのID | [number](#number) |

### vector3

3次元ベクトルの情報を持っている変数  
プロパティ一覧:

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| x | x座標の値 | [number](#number) |
| y | y座標の値 | [number](#number) |
| z | z座標の値 | [number](#number) |
| xyz | x座標とy座標とz座標の値 | [string](#string) |

### position

座標の情報を持っている変数  
プロパティ一覧:  
([vector3](#vector3)のプロパティもすべて使用できます)

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| world | 座標のワールド | [world](#world) |
| position | 座標 | [position](#position) |

### block

ブロックの情報を持っている変数  
プロパティ一覧:  
([vector3](#vector3),[position](#position)のプロパティもすべて使用できます)

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| name | ブロックの名前 | [string](#string) |
| id | ブロックのID | [number](#number) |
| damage | ブロックのダメージ値 | [number](#number) |

### entity

エンティティの情報を持っている変数  
プロパティ一覧:  
([vector3](#vector3),[position](#position)のプロパティもすべて使用できます)

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| id | エンティティのID | [number](#number) |
| nameTag | エンティティの頭の上に浮いている名前 | [string](#string) |
| health | エンティティの体力 | [number](#number) |
| maxHealth | エンティティの最大体力 | [number](#number) |
| yaw | エンティティの体の向き | [number](#number) |
| pitch | エンティティの頭の向き | [number](#number) |
| direction | エンティティの向いている方角 (0=南, 1=西, 2=北, 3=東) | [number](#number) |

### human

人間の情報を持っている変数  
プロパティ一覧:  
([vector3](#vector3),[position](#position),[entity](#entity)のプロパティもすべて使用できます)  

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| hand | プレイヤーの手にあるアイテム | [item](#item) |
| food | プレイヤーの空腹度 | [number](#number) |

### player

プレイヤーの情報を持っている変数  
プロパティ一覧:  
([vector3](#vector3),[position](#position),[entity](#entity),[human](#human)のプロパティもすべて使用できます)

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| name | プレイヤーの名前 | [string](#string) |

### event

イベントの情報を持っている変数  
プロパティ一覧:  

|  プロパティ名  |  説明  | 型 |
| ---- | ---- | ---- |
| name | イベントの名前 | [string](#string) |

## デフォルト変数の一覧

| 変数名 | 説明 | 型 | 条件 |
| ---- | ---- | ---- | ---- |
| server_name | サーバーの名前 | [string](#string) | - |
| microtime | 現在のマイクロ秒 | [number](#number) | - |
| time | 現在の時刻 | [string](#string) | - |
| date | 現在の日付 | [string](#string) | - |
| default_world | デフォルトのワールド名 | [string](#string) | - |
| onlines | オンラインのプレイヤー名 | [list [string]](#list) | - |
| ops | opの名前 | [list [string]](#list) | - |
| event | レシピを実行したときのイベント | [event](#event) | - |
| target | 実行したプレイヤー| [player](#player) | プレイヤーが実行したとき |
| target | 実行したエンティティ | [entity](#entity) | プレイヤー以外のエンティティが実行したとき |

### トリガーで使用できる変数
[トリガーのページへ](https://github.com/aieuo/Mineflow/wiki/トリガー)