[🇺🇸 English](CircleImage) | [🇯🇵 日本語](CircleImage-ja)

# CircleImage 
クラス: CircleImageView<br>
継承元: [[NetworkImageView\|NetworkImage]]<br>

## プラットフォームサポート
- ✅ **UIKit**: 完全サポート（すべての属性が利用可能）
- ✅ **SwiftUI**: 完全サポート（円形クリップシェイプ付きAsyncImageにマップ）

## NetworkImageの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| defaultImage | - | string | imageViewに設定したいデフォルト画像の名前。| |
| errorImage | - | string | imageViewが設定したい画像のダウンロードに失敗した際に設定される画像の名前。| |
| loadingImage | - | string | imageViewが設定したい画像をダウンロード中に設定される画像の名前。| |
| contentMode | - | string | imageView.contentMode。デフォルトはUIViewContentMode.scaleAspectFill。<br>利用可能なリストは以下の通り<br>AspectFill: UIViewContentMode.scaleAspectFill<br>AspectFit: UIViewContentMode.scaleAspectFit<br>Center: UIViewContentMode.center| |

## NetworkImageの関数
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> CircleImageView
```
このメソッドはJSONファイルから作成される際に呼び出されます。<br>
CircleImageViewクラスを継承するクラスを作成する際はこのメソッドをオーバーライドしてください。