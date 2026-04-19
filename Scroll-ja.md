[🇺🇸 English](Scroll) | [🇯🇵 日本語](Scroll-ja)

# Scroll 
class: SJUIScrollView<br>
inherites: UIScrollView<br>

## Scrollの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| showsHorizontalScrollIndicator | - | boolean | scrollview.showsHorizontalScrollIndicator。<br>デフォルトはfalseです。 | |
| showsVerticalScrollIndicator | - | boolean | scrollview.showsVerticalScrollIndicator<br>デフォルトはfalseです。  | |
| maxZoom | - | float | scrollview.maximumZoomScale。 | |
| minZoom | - | float | scrollview.minimumZoomScale。 | |
| paging | - | boolean | scrollview.isPagingEnabled。<br>デフォルトはシステムデフォルトです。 | |
| bounces | - | boolean | scrollview.bounces。<br>デフォルトはシステムデフォルトです。 | |
| scrollEnabled | - | boolean | scrollview.scrollEnabled。<br>デフォルトはシステムデフォルトです。 | |
| contentInsetAdjustmentBehavior | - | string | scrollView.contentInsetAdjustmentBehavior。<br>デフォルトはシステムデフォルトです。<br>リストは以下の通りです<br>automatic: UIScrollView.ContentInsetAdjustmentBehavior.automatic<br>always: UIScrollView.ContentInsetAdjustmentBehavior.always<br>never: UIScrollView.ContentInsetAdjustmentBehavior.never<br>scrollableAxes: UIScrollView.ContentInsetAdjustmentBehavior.scrollableAxes | |
| onclick | - | string | この属性でonclickイベントを定義できます。この属性で作成されたセレクターはUITapGestureRecognizerに設定され、UITapGestureRecognizerがビューに追加されます。 | |

## Scrollのプロパティ

### 静的プロパティ
```swift
open class var viewClass: SJUIScrollView.Type
```
このプロパティは、createFromJSONメソッドでどのクラスを生成するかを決定するために使用されます。
SJUIScrollViewを継承したクラスを作成する際は、このプロパティでビューのクラスを定義してください。

### 継承されたプロパティ
SJUIScrollViewは、UIScrollViewとSJUIViewからすべてのプロパティを継承しています：
- コンテンツサイズとオフセットの管理
- ズームスケールプロパティ（maximumZoomScale、minimumZoomScale）
- スクロールインジケーターと動作設定
- SJUIViewからのタッチとジェスチャー処理
- レイアウト制約の管理
- UIScrollViewDelegateのデリゲートサポート

## Scrollの関数

### 静的メソッド
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUIScrollView
```
このメソッドは、JSONファイルからスクロールビューが作成される際に呼び出されるファクトリメソッドです。<br>
SJUIScrollViewクラスを継承したクラスを作成する際は、このメソッドをオーバーライドしてください。

### デリゲートサポート
SJUIScrollViewは、ターゲットがUIScrollViewDelegateに準拠している場合、自動的にターゲットをデリゲートとして設定します。
これにより、以下のようなスクロールイベントの処理が可能になります：
- `scrollViewDidScroll(_:)`
- `scrollViewDidEndScrollingAnimation(_:)`
- ズーム機能のための`viewForZooming(in:)`
- `scrollViewDidZoom(_:)`

### イベント処理
SJUIScrollViewは、以下を通じてタッチイベントをサポートします：
- タップジェスチャー認識のための`onclick`属性
- SJUIViewのタッチ処理システムとの統合
- 完全なUIScrollViewジェスチャー認識（パン、ピンチなど）
- JSON属性を通じたカスタム角丸サポート

### 継承されたメソッド
SJUIScrollViewは、UIScrollViewとSJUIViewからすべてのメソッドを継承しています：
- スクロール位置管理（`setContentOffset`、`scrollRectToVisible`など）
- ズーム機能（`setZoomScale`、`zoom(to:animated:)`など）
- SJUIViewからのタッチとジェスチャー処理
- レイアウト制約の管理
- コンテンツサイズの計算と管理