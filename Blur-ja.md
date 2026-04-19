[🇺🇸 English](Blur) | [🇯🇵 日本語](Blur-ja)

# Blur 
クラス: SJUIVisualEffectView<br>
継承元: UIVisualEffectView<br>

## プラットフォームサポート
- ✅ **UIKit**: 完全サポート（すべての属性が利用可能）
- ✅ **SwiftUI**: 完全サポート（カスタムblurモディファイアにマップ）

## Blurの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| effectStyle | - | string | UIBlurEffectStyle。<br>利用可能なリストは以下の通り。<br>Light: UIBlurEffectStyle.light<br>Dark: UIBlurEffectStyle.dark<br>ExtraLight: UIBlurEffectStyle.extraLight | |
| onclick | - | string | この属性でonclickイベントを定義できます。この属性で作成されたセレクターはUITapGestureRecognizerに設定され、UITapGestureRecognizerがビューに追加されます。 | |

## Blurの関数
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUIVisualEffectView
```
このメソッドはJSONファイルから作成される際に呼び出されます。<br>
SJUIVisualEffectViewクラスを継承するクラスを作成する際はこのメソッドをオーバーライドしてください。