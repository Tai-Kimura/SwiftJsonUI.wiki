[🇺🇸 English](GradientView) | [🇯🇵 日本語](GradientView-ja)

# GradientView 
クラス: GradientView<br>
継承元: [[SJUIView\|View]]<br>

## プラットフォームサポート
- ✅ **UIKit**: 完全サポート（すべての属性が利用可能）
- ✅ **SwiftUI**: 完全サポート（LinearGradientにマップ）

## GradientViewの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| gradient | - | string array | グラデーションの色。| |
| gradientDirection | - | string | グラデーションの方向。<br>この属性には3つのタイプがあります（"Vertical"、"Horizontal"、"Oblique"）| |
| locations | - | float array | 各グラデーション色の位置。値は0.0から1.0の間である必要があります。| |