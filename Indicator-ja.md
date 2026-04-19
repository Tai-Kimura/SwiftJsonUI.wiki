[🇺🇸 English](Indicator) | [🇯🇵 日本語](Indicator-ja)

# Indicator（アクティビティインジケーター）
class: UIActivityIndicatorView<br>

## Indicatorの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| indicatorStyle | - | string | indicator.activityIndicatorStyle。<br>デフォルトはUIActivityIndicatorViewStyle.medium。<br>オプション：<br>medium: UIActivityIndicatorViewStyle.medium<br>large: UIActivityIndicatorViewStyle.large| |
| color | - | string | indicator.color。<br>SJUIViewCreatorの'findColorFunc'変数を設定することで、独自のカラー関数を定義できます。この関数はすべてのカラータイプの属性に対して呼び出されます。 | |
| hidesWhenStopped | - | boolean | indicator.hidesWhenStopped。<br>アニメーションが停止したときにインジケーターを隠すかどうかを制御するブール値。 | |