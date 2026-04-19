[🇺🇸 English](CircleView) | [🇯🇵 日本語](CircleView-ja)

# CircleView 
クラス: SJUICircleView<br>
継承元: UIView<br>

## プラットフォームサポート
- ✅ **UIKit**: 完全サポート（すべての属性が利用可能）
- ✅ **SwiftUI**: 完全サポート（CircleまたはRoundedRectangleにマップ）

## CircleViewの関数
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUIVisualEffectView
```
このメソッドはJSONファイルから作成される際に呼び出されます。<br>
SJUICircleViewクラスを継承するクラスを作成する際はこのメソッドをオーバーライドしてください。