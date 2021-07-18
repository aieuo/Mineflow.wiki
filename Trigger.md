# Trigger

## Command trigger
コマンドを実行した時に発火します．  
variables: 

| name | description | type |
| ---- | ---- | ---- |
| cmd | コマンドを空白で区切った最初の部分 | [string](https://github.com/aieuo/Mineflow/wiki/Variable#string) |
| args | コマンドを空白で区切った2つ目以降(`/warp aieuo` を実行した時、 `{args.0}` はaieuo)  | [list [string]](https://github.com/aieuo/Mineflow/wiki/Variable#list) |

## Block trigger
ブロックを触ったときに発火します．  
variables:  

| name | description | type |
| ---- | ---- | ---- |
| block | 触ったブロック | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |

## Time trigger
特定の時間になったときに発火します．
variables:

| name | description | type |
| ---- | ---- | ---- |
| hour | 時間 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
| minutes | 分 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
| seconds | 秒 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |


## Event trigger
### When a player chats
| name | description | type |
| ---- | ---- | ---- |
| target | チャットを送信したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| message | チャット内容 | [string](https://github.com/aieuo/Mineflow/wiki/Variable#string) |
### When a player executes a command
| name | description | type |
| ---- | ---- | ---- |
| target | チャットを送信したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| message | コマンド全体 | [string](https://github.com/aieuo/Mineflow/wiki/Variable#string) |
| cmd | コマンド名 | [string](https://github.com/aieuo/Mineflow/wiki/Variable#string) |
| args | コマンドパラメータ | [list [string]](https://github.com/aieuo/Mineflow/wiki/Variable#list) |
### When the player touches the block
| name | description | type |
| ---- | ---- | ---- |
| target | ブロックを触ったプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| block | 触ったブロック | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |
### When a player joins a server
| name | description | type |
| ---- | ---- | ---- |
| target | サーバーに参加したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a player leaves the server
| name | description | type |
| ---- | ---- | ---- |
| target | サーバーから退出したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a player breaks a block
| name | description | type |
| ---- | ---- | ---- |
| target | ブロックを壊したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| block | 壊したブロック | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |
### When a player places a block
| name | description | type |
| ---- | ---- | ---- |
| target | ブロックを置いたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| block | 置いたブロック | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |
### When the server start
| name | description | type |
| ---- | ---- | ---- |
### When the text of the sign is changed
| name | description | type |
| ---- | ---- | ---- |
| target | 看板に書いたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| sign_lines | 看板の文字 | [list [string]](https://github.com/aieuo/Mineflow/wiki/Variable#list) |
| block | 看板 | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |
### When a player takes damage
| name | description | type |
| ---- | ---- | ---- |
| target | ダメージを受けたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| damager | 攻撃したプレイヤー(エンティティ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| damage | ダメージ量 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
| cause | ダメージを受けた原因 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
### When a player attacks
| name | description | type |
| ---- | ---- | ---- |
| target | 攻撃したプレイヤー(エンティティ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| damaged | ダメージを受けたプレイヤー(エンティティ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| damage | ダメージ量 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
| cause | ダメージを受けた原因 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
### When a player toggles their flying state
| name | description | type |
| ---- | ---- | ---- |
| target | プレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| state | 飛行しているか | [bool](https://github.com/aieuo/Mineflow/wiki/Variable#bool) |
### When a player dies
| name | description | type |
| ---- | ---- | ---- |
| target | 死亡したプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| killer | 殺したプレイヤー (プレイヤーに殺された場合のみ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a entity or player dies
| name | description | type |
| ---- | ---- | ---- |
| target | 死亡したエンティティ | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| killer | 殺したプレイヤー (プレイヤーに殺された場合のみ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a player switches to another world
| name | description | type |
| ---- | ---- | ---- |
| target | ワールドを移動したプレイヤー(エンティティ) | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| origin_world | 移動元のワールド | [world](https://github.com/aieuo/Mineflow/wiki/Variable#world) |
| target_world | 移動先のワールド | [world](https://github.com/aieuo/Mineflow/wiki/Variable#world) |
### When a player crafts
| name | description | type |
| ---- | ---- | ---- |
| target | クラフトしたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| inputs | 材料 | [list [item]](https://github.com/aieuo/Mineflow/wiki/Variable#list) |
| outputs | クラフトしてできたアイテム | [list [item]](https://github.com/aieuo/Mineflow/wiki/Variable#list) |
### When a player drops an item
| name | description | type |
| ---- | ---- | ---- |
| target | アイテムを捨てたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| item | 捨てられたアイテム | [item](https://github.com/aieuo/Mineflow/wiki/Variable#item) |
### When the furnace burns
| name | description | type |
| ---- | ---- | ---- |
| fuel | 燃料 | [item](https://github.com/aieuo/Mineflow/wiki/Variable#item) |
### When a world loaded
| name | description | type |
| ---- | ---- | ---- |
| world | 読み込まれたワールド | [world](https://github.com/aieuo/Mineflow/wiki/Variable#world) |
### When a player sleeps in the bed
| name | description | type |
| ---- | ---- | ---- |
| target | ベッドに入ったプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| block | ベッド | [block](https://github.com/aieuo/Mineflow/wiki/Variable#block) |
### When a player changes their own skin
| name | description | type |
| ---- | ---- | ---- |
| target | プレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a player\qs hunger level is reduced
| name | description | type |
| ---- | ---- | ---- |
| target | プレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| amount | 空腹度の減った量 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
| cause | 空腹度が減った原因 | [number](https://github.com/aieuo/Mineflow/wiki/Variable#number) |
### When a player eat an item
| name | description | type |
| ---- | ---- | ---- |
| target | アイテムを食べたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| item | アイテム | [item](https://github.com/aieuo/Mineflow/wiki/Variable#item) |
### When a player moves
| name | description | type |
| ---- | ---- | ---- |
| target | 動いたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| move_to | 元々いた場所 | [location](https://github.com/aieuo/Mineflow/wiki/Variable#location) |
| move_from | 移動先の場所 | [location](https://github.com/aieuo/Mineflow/wiki/Variable#location) |
### When a player toggles their sneaking state
| name | description | type |
| ---- | ---- | ---- |
| target | プレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| state | スニークしているか | [bool](https://github.com/aieuo/Mineflow/wiki/Variable#bool) |
### When a player toggles their sprinting state
| name | description | type |
| ---- | ---- | ---- |
| target | プレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| state | 走っているか | [bool](https://github.com/aieuo/Mineflow/wiki/Variable#bool) |
### When a player jumps
| name | description | type |
| ---- | ---- | ---- |
| target | ジャンプしたプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
### When a projectile hits an entity
| name | description | type |
| ---- | ---- | ---- |
| target | 当たったエンティティ | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player), [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
| projectile | 発射されたもの | [entity](https://github.com/aieuo/Mineflow/wiki/Variable#entity) |
### When a player pick up an item
| name | description | type |
| ---- | ---- | ---- |
| target | アイテムを拾ったプレイヤー | [player](https://github.com/aieuo/Mineflow/wiki/Variable#player) |
| item | アイテム | [item](https://github.com/aieuo/Mineflow/wiki/Variable#item) |