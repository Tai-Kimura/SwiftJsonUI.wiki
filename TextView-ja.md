[🇺🇸 English](TextView) | [🇯🇵 日本語](TextView-ja)

# TextView 
class: SJUITextView<br>
inherites: UITextView<br>

## TextView の属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| font | - | string | textFieldのフォント名。 | |
| fontSize | - | float | textFieldのフォントサイズ。 | |
| fontColor | - | string | textField.textColor。 | |
| hint | - | string | NSLocalizedString(hint, comment:"")がtextField.hintに設定されます。| |
| hintFont | - | string | textFieldのヒントフォント名。 | |
| hintColor | - | string | ヒントのフォント色。 | |
| hideOnFocused | - | boolean | この属性がtrueでフォーカスされている場合、ヒントが非表示になります。 | |
| flexible | - | boolean | この属性がtrueの場合、frame.size.heightがminHeightとmaxHeightの間でコンテンツサイズに応じて変更されます。 | |
| containerInset | - | float array\| string | textView.textContainerInset。<br>Float配列または「\|」で区切られた文字列がtextView.textContainerInsetに設定されます。<br>配列のサイズが1の場合、すべての位置に同じ値が設定されます。<br>配列のサイズが2の場合、最初の値が上下に、2番目の値が左右に設定されます。<br>配列のサイズが3の場合、インデックスと位置は以下の通り：<br>0: 上<br>1: 左右<br>2: 下<br>配列のサイズが4の場合、インデックスと位置は以下の通り：<br>0: 上<br>1: 左<br>2: 下<br>3: 右| |
| returnKeyType | - | string | textField.returnKeyType。デフォルトはUIReturnKeyType.done<br>リストは以下の通り：<br>Done: UIReturnKeyType.done<br>Done: UIReturnKeyType.done<br>Next: UIReturnKeyType.next<br>Search: UIReturnKeyType.search<br>Send: UIReturnKeyType.send<br>Go: UIReturnKeyType.go<br>Route: UIReturnKeyType.route<br>Yahoo: UIReturnKeyType.yahoo<br>Google: UIReturnKeyType.google | |
## TextView のプロトコル

### SJUITextViewDelegate
```swift
@objc public protocol SJUITextViewDelegate
```
UITextViewDelegateを超えた追加機能を持つSJUITextView用のデリゲートプロトコル。

```swift
func textViewDidChangeFrame(textView: SJUITextView)
```
テキストビューのフレームが変更されたときに呼び出されます。フレキシブル高テキストビューに特に役立ちます。

## TextView のプロパティ

### 静的プロパティ
```swift
open class var viewClass: SJUITextView.Type
```
このプロパティは、createFromJSONメソッドでどのクラスをインフレートするかを決定するために使用されます。
SJUITextViewを継承するクラスを作成する際は、このプロパティでビューのクラスを定義する必要があります。

```swift
static var textColor: UIColor
```
テキストビューのデフォルトテキスト色（デフォルト：black）。

### インスタンスプロパティ
```swift
public var maxHeight: CGFloat
```
フレキシブルテキストビューの最大高制約（デフォルト：0、制限なしを意味）。

```swift
public var minHeight: CGFloat
```
フレキシブルテキストビューの最小高制約（デフォルト：21.0）。

```swift
public var flexible: Bool
```
テキストビューの高がコンテンツに応じて自動調整されるかどうか（デフォルト：false）。
trueの場合、コンテンツに基づいてminHeightとmaxHeightの間で高が変化します。

```swift
public var placeHolder: SJUILabel!
```
テキストビューが空の場合に表示されるプレースホルダーラベル。自動的に管理されます。

```swift
public var hasContainer: Bool
```
テキストビューがコンテナービューを持っているかどうか（デフォルト：false）。

```swift
public var fontSize: CGFloat
```
テキストビューのフォントサイズ（デフォルト：12.0）。

```swift
public var hideOnFocused: Bool
```
テキストビューがフォーカスを得たときにプレースホルダーを非表示にするかどうか（デフォルト：true）。

```swift
public var hintColor: UIColor
```
ヒント/プレースホルダーテキストの色。

```swift
public var hintFont: String
```
ヒント/プレースホルダーテキストのフォント名。

```swift
weak var sjuiDelegate: SJUITextViewDelegate?
```
フレーム変更イベントやその他のSJUITextView固有のコールバックを処理するカスタムデリゲート。

### オーバーライドプロパティ
```swift
override var text: String!
```
自動プレースホルダー管理付きのテキストコンテンツ。テキストを設定するとプレースホルダーの表示が更新されます。

```swift
override var attributedText: NSAttributedString!
```
自動プレースホルダー管理付きの属性付きテキストコンテンツ。

```swift
var hint: String!
```
プレースホルダーラベルの更新を管理するカスタムセッター付きのヒント/プレースホルダーテキスト。

## TextView の関数

### イニシャライザー
```swift
override init(frame: CGRect, textContainer: NSTextContainer?)
required init?(coder aDecoder: NSCoder)
```
プレースホルダー機能と通知オブザーバーを設定するカスタムイニシャライザー。

### 静的メソッド
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUITextView
```
テキストビューがJSONファイルから作成される際に呼び出されるファクトリメソッド。<br>
SJUITextViewクラスを継承するクラスを作成する際は、このメソッドをオーバーライドしてください。

### インスタンスメソッド
```swift
func setPlaceHolderIfNeeded()
```
現在のテキストコンテンツとフォーカス状態に基づいてプレースホルダーの表示を更新します。
テキストが変更されたりフォーカスが変更されたりしたときに自動的に呼び出されます。

### オーバーライドメソッド
```swift
override func draw(_ rect: CGRect)
```
プレースホルダーのレンダリングとレイアウトを処理するカスタム描画実装。

```swift
override func observeValue(forKeyPath keyPath: String?, of object: Any?, change: [NSKeyValueChangeKey : Any]?, context: UnsafeMutableRawPointer?)
```
フレキシブルテキストビューのコンテンツサイズ変更用のキー値監視ハンドラー。
フレーム調整とデリゲートコールバックをトリガーします。

### 通知メソッド
```swift
@objc func textChanged()
```
テキストコンテンツが変更されたときに呼び出される通知ハンドラー。
プレースホルダーの表示を更新し、バインディング更新をトリガーします。

```swift
@objc func textBeginEditing()
```
テキスト編集が開始されたとき（ファーストレスポンダーになったとき）に呼び出される通知ハンドラー。
hideOnFocused設定に基づいてプレースホルダーの表示を管理します。

```swift
@objc func textEndEditing()
```
テキスト編集が終了したとき（ファーストレスポンダーを辞めたとき）に呼び出される通知ハンドラー。
テキストが空の場合にプレースホルダーを復元します。

### 自動機能
SJUITextViewはいくつかの自動機能を提供します：
- **フレキシブル高**: flexibleがtrueの場合、コンテンツに基づいて高を自動調整
- **プレースホルダー管理**: テキストコンテンツとフォーカスに基づいてプレースホルダーを表示/非表示
- **コンテンツサイズ監視**: レイアウト更新のためのコンテンツサイズ変更の監視
- **通知統合**: テキスト変更通知の自動登録
- **デリゲートコールバック**: フレーム変更やその他のイベント用のsjuiDelegateメソッドの呼び出し