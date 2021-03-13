# 新しいアクションを追加する
新しいアクションを追加するには`aieuo\mineflow\flowItem\FlowItem`を継承したクラスを作成し，
```php
FlowItemFactory::register(FlowItem $action)
```
で登録します．

例
```php
<?php
class ClearInventory extends FlowItem implements PlayerFlowItem {
    use PlayerFlowItemTrait;

    /** @var string $id **/
    protected $id = "clearInventory"; // 任意の重複しないid

    /** @var string $name **/
    protected $name = "action.aiueo.name"; // アクションの名前 (ゲーム内では aieuo\mineflow\utils\Language::replace() に渡した値が表示されます)
    /** @var string $detail **/
    protected $detail = "action.aiueo.detail"; // アクションの説明 (例: {%0}のインベントリを空にする)
    /** @var array $detailDefaultReplace **/
    protected $detailDefaultReplace = ["player"]; // アクションを追加する前の$this->detail の置き換えに使用します (例: playerのインベントリを空にする)

    /** @var string $category **/
    protected $category = Category::INVENTORY;

    public function __construct(string $player = "") {
        $this->setPlayerVariableName($player); // 初期化
    }

    public function isDataValid(): bool {
        return $this->getPlayerVariableName() !== ""; // プレイヤー変数名が空白の時は実行しない
    }

    public function getDetail(): string {
        if (!$this->isDataValid()) return $this->getName();
        return Language::get($this->detail, [$this->getPlayerVariableName()]);
    }

    public function execute(Recipe $origin): \Generator {
        $this->throwIfCannotExecute(); // $this->isDataValie() を呼び出して実行できないときは例外を投げる

        $player = $this->getPlayer($origin); // プレイヤーを取得する
        $this->throwIfInvalidPlayer($player); // プレイヤーがオンラインかチェックする

        $player->aiueo(); // 何かする
        yield true; // ジェネレータ用 yield false; の場合はレシピの実行を一時停止する (Waieuo\mineflow\flowItem\action\Wait参照)
    }

    public function getEditForm(array $variables = []): Form { // アクションを追加する時のフォーム
        return (new CustomForm($this->getName()))
            ->setContents([
                new Label($this->getDescription()),
                new PlayerVariableDropdown($variables, $this->getPlayerVariableName()), // プレイヤー変数を選択するためのドロップダウン
                new CancelToggle(), // このトグルを選択した場合はフォーム入力のエラーを無視して前のフォーム(アクション一覧)に戻る
            ]);
    }

    public function parseFromFormData(array $data): array { // フォームで受け取った値をself::loadSaveData() に渡すために整形する
        return ["contents" => [$data[1]], "cancel" => $data[2]]; // cancelはCancelToggleの値を入れる
    }

    public function loadSaveData(array $content): FlowItem { // 保存していたデータを読み込む
        $this->setPlayerVariableName($content[0]);
        return $this;
    }

    public function serializeContents(): array { // 保存する
        return [$this->getPlayerVariableName()];
    }
}
```
プレイヤー変数を使用するアクションなら`PlayerFlowItem`と`PlayerFlowItemTrait`を使用します
ブロックなら`BlockFlowItem`と`BlockFlowItemTrait`のようにアクション内で使用するMineflow変数の型に合わせたものを追加していきます


# アクションを条件にする
アクションにaieuo\mineflow\flowItem\condition\Conditionをimplementsします

## 条件の判定
FlowItem::execute() の戻り値に判定結果を指定します
```php
public function execute(Recipe $origin): \Generator {
    $this->throwIfCannotExecute();

    $player = $this->getPlayer($origin);
    $this->throwIfInvalidPlayer($player);

    yield true;
    return $player->isOp();
}
```


# メッセージを追加，変更する
```php
aieuo\mineflow\utils\Language::add(array $messages, string $languageName)
```
$messagesはキーに置き換え用のキー，値にメッセージが入った配列

# アクションのカテゴリを追加する
```php
aieuo\mineflow\utils\Category::addCategory(string $category): bool;
```
すでに同じ名前のカテゴリが存在して追加できなかった時はfalseが返ってくる


# イベントトリガを追加する
EventTriggerを継承したクラスを作成し，
```php
aieuo\mineflow\trigger\event\EventTriggerList::add(EventTrigger $trigger);
```
で登録する

例
```php
<?php

namespace aieuo\mineflow\trigger\event;

class AiueoEventTrigger extends EventTrigger {

    public function __construct(string $subKey = "") {
        parent::__construct(AiueoEvent::class, $subKey); // クラス名を渡す
    }

    public function getTargetEntity(Event $event): ?Entity {
        return $event->getPlayer(); // {target}変数に入るエンティティを返す
    }

    public function getVariables($event): array { // アクションを実行したときにレシピに追加する変数を返す (array<string, Variable>)
        $target = $event->getPlayer();
        $block = $event->getBlock();
        return array_merge(DefaultVariables::getPlayerVariables($target), DefaultVariables::getBlockVariables($block));
    }

    public function getVariablesDummy(): array { // self::getVariables() で返す変数と同じ変数名で中身を含まないダミーを返す
        return [
            "target" => new DummyVariable("target", DummyVariable::PLAYER),
            "block" => new DummyVariable("block", DummyVariable::BLOCK),
        ];
    }
}
```


# 変数の型を追加する
`aieuo\mineflow\variable\ObjectVariable`を継承したクラスを作成する
```php
class AiueoObjectVariable extends ObjectVariable {
    public function getValueFromIndex(string $index): ?Variable { // {変数名.$index}のように書いた時に置き換える変数を取得する
        switch ($index) {
            case "name":
                $variable = new StringVariable("aieuo", "name"); // {変数名.name} => aieuo
                break;
            default:
                return null;
        }
        return $variable;
    }
}
```

# フォームAPI
## Input
```php
public function __construct(string $text, string $placeholder = "", string $default = "", bool $required = false)
```
$requiredにtrueを渡すと空白のまま送信された時フォームを再送信してエラーメッセージを表示する

## NumberInput
```php
public function __construct(string $text, string $placeholder = "", string $default = "", bool $required = false, ?float $min = null, ?float $max = null, array $excludes = [])
```
数字以外が入力された時フォームを再送信してエラーメッセージを表示する

## ExampleInput
```php
public function __construct(string $text, string $example = "", string $default = "", bool $required = false)
```
Inputのplaceholderに`Language::get("form.example", [$example])`を渡す

## ExampleNumberInput
```php
public function __construct(string $text, string $example = "", string $default = "", bool $required = false, ?float $min = null, ?float $max = null, array $excludes = [])
```
NumberInputのplaceholderに`Language::get("form.example", [$example])`を渡す

## CancelToggle
選択された場合Inputの空白チェックなどを無視して前のフォームに戻る

## PlayerVariableDropdown, BlockVariableDropdown, ItemVariableDropdown, PositionVariableDropdown ...
名前の型の変数を選択するドロップダウンを表示する