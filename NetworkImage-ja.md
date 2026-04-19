[🇺🇸 English](NetworkImage) | [🇯🇵 日本語](NetworkImage-ja)

# NetworkImage 
クラス: NetworkImageView<br>
継承元: [[SJUIImageView\|Image]]<br>
子クラス: [[CircleImageView\|CircleImage]]

## プラットフォームサポート
- ✅ **UIKit**: 完全サポート（すべての属性が利用可能）
- ✅ **SwiftUI**: 完全サポート（AsyncImageにマップ）

## NetworkImageの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| defaultImage | - | string | imageViewに設定したいデフォルト画像の名前。| |
| errorImage | - | string | imageViewが設定したい画像のダウンロードに失敗した際に設定される画像の名前。| |
| loadingImage | - | string | imageViewが設定したい画像をダウンロード中に設定される画像の名前。| |
| contentMode | - | string | imageView.contentMode。デフォルトはUIViewContentMode.scaleAspectFill。<br>利用可能なリストは以下の通り<br>AspectFill: UIViewContentMode.scaleAspectFill<br>AspectFit: UIViewContentMode.scaleAspectFit<br>Center: UIViewContentMode.center| |

## NetworkImageの関数
```swift
open func setImageResource(_ image: UIImage?)
```
ローカル画像を設定するためのメソッドです。<br>このメソッドが呼び出されると、ダウンローダーはキャンセルされます。
```swift
open func setImageURL(string: String!)
```
```swift
open func setImageURL(url: URL)
```
リモート画像を設定するためのメソッドです。<br>このメソッドが呼び出されると、ダウンローダーはダウンロードを開始します。<br>画像がダウンロードされると、保存されたファイルサイズが制限に達するまでディスクに保存されます。
```swift
@discardableResult open class func deleteCacheForPath(url: URL!) -> Bool
```
画像キャッシュをクリアするためのメソッドです。
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> NetworkImageView
```
このメソッドはJSONファイルから作成される際に呼び出されます。<br>
NetworkImageViewクラスを継承するクラスを作成する際はこのメソッドをオーバーライドしてください。