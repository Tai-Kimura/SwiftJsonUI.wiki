[🇺🇸 English](Image) | [🇯🇵 日本語](Image-ja)

# Image 
class: SJUIImageView<br>
inherites: UIImageView<br>
child classes: [[NetworkImageView\|NetworkImage]]

## Image の属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| src | ✅ | ✅ | ✅ | ✅ | string | imageViewに設定したい画像の名前。| |
| highlightSrc | ✅ | ✅ | ❌ | ❌ | string | ハイライトされたときにimageViewに設定したい画像の名前。| |
| contentMode | ✅ | ✅ | ✅ | ✅ | string | imageView.contentMode。デフォルトはUIViewContentMode.center。<br>リストは以下の通り：<br>AspectFill: UIViewContentMode.scaleAspectFill<br>AspectFit: UIViewContentMode.scaleAspectFit<br>Center: UIViewContentMode.center| |

## Image のプロパティ

### 静的プロパティ
```swift
open class var viewClass: SJUIImageView.Type
```
このプロパティは、createFromJSONメソッドでどのクラスをインフレートするかを決定するために使用されます。
SJUIImageViewを継承するクラスを作成する際は、このプロパティでビューのクラスを定義する必要があります。

### インスタンスプロパティ
```swift
public var canTap: Bool
```
イメージビューがタップされ、タッチイベントに応答できるかどうか。デフォルトはfalse。
trueに設定すると、タッチ処理とジェスチャー認識が有効になります。

```swift
internal var filter: SJUIView?
```
タッチ処理と視覚効果に使用される内部フィルタービュー。
タッチ処理システムによって自動的に管理されます。

### 継承プロパティ
SJUIImageViewはUIImageViewとSJUIViewからすべてのプロパティを継承します：
- イメージ表示プロパティ（image、highlightedImageなど）
- コンテンツモードとスケーリングオプション
- SJUIViewからのタッチとジェスチャー処理
- レイアウト制約管理
- 表示とスタイルプロパティ

## Image の関数

### 静的メソッド
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUIImageView
```
イメージビューがJSONファイルから作成される際に呼び出されるファクトリメソッド。<br>
SJUIImageViewクラスを継承するクラスを作成する際は、このメソッドをオーバーライドしてください。

### インスタンスメソッド
```swift
func setMask()
```
適切なタッチイベント処理のための内部タッチ処理マスクを設定します。
タッチ処理が有効になったときに自動的に呼び出されます。

### オーバーライドメソッド
```swift
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?)
```
タップイベントと視覚フィードバックを管理するタッチ処理メソッド。
canTapがtrueに設定されている場合のみアクティブになります。

```swift
@objc override func onBeginTap()
@objc override func onEndTap()
```
SJUIViewから継承されたカスタムタッチ開始・終了処理。
タッチインタラクション中の視覚フィードバックを提供します。

### イベント処理
SJUIImageViewは次のようなタッチイベントをサポートします：
- タッチ処理を有効/無効にする`canTap`プロパティ
- SJUIViewのタッチ処理システムとの統合
- JSON設定を通じたonclickイベントのサポート
- 継承機能を通じたジェスチャー認識サポート