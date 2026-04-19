[🇺🇸 English](Collection) | [🇯🇵 日本語](Collection-ja)

# Collection 
class: SJUICollectionView<br>
inherites: UICollectionView<br>

## Collectionの属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| showsHorizontalScrollIndicator | - | boolean | scrollview.showsHorizontalScrollIndicator。<br>デフォルトはfalseです。 | |
| showsVerticalScrollIndicator | - | boolean | scrollview.showsVerticalScrollIndicator<br>デフォルトはfalseです。  | |
| paging | - | boolean | scrollview.isPagingEnabled。<br>デフォルトはシステムデフォルトです。 | |
| horizontalScroll | - | boolean | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>この属性がtrueに設定されると、collectionViewLayoutの方向がUICollectionViewScrollDirection.horizontalに設定されます。 | |
| insets | - | string\|float array | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>float配列または「\|」で区切られた文字列がcollectionViewFlowLayout.sectionInsetに設定されます。<br>配列のサイズが1の場合、すべての位置に同じ値が設定されます。<br>配列のサイズが2の場合、最初の値が上下に、2番目の値が左右に設定されます。<br>配列のサイズが3の場合、インデックスと位置は以下の通りです。<br>0: 上<br>1: 左と右<br> 2: 下<br>配列のサイズが4の場合、インデックスと位置は以下の通りです。<br>0: 上<br>1: 左<br>2: 下<br>3: 右 | |
| insetHorizontal | - | float | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>この属性はcollectionViewFlowLayout.sectionInsetの左と右の値に設定されます。 | |
| insetVertical | - | float | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>この属性はcollectionViewFlowLayout.sectionInsetの上と下の値に設定されます。 | |
| columnSpacing | - | float | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>この属性はcollectionViewFlowLayout.minimumInteritemSpacingに設定されます。 | |
| lineSpacing | - | float | この属性は、collectionViewLayoutがUICollectionViewFlowLayoutの場合のみ有効です。<br>この属性はcollectionViewFlowLayout.minimumLineSpacingに設定されます。 | |
| contentInsetAdjustmentBehavior | - | string | scrollView.contentInsetAdjustmentBehavior。<br>デフォルトはシステムデフォルトです。<br>リストは以下の通りです<br>automatic: UIScrollView.ContentInsetAdjustmentBehavior.automatic<br>always: UIScrollView.ContentInsetAdjustmentBehavior.always<br>never: UIScrollView.ContentInsetAdjustmentBehavior.never<br>scrollableAxes: UIScrollView.ContentInsetAdjustmentBehavior.scrollableAxes | |
| contentInsets | - | string\|float array | コレクションビューのコンテンツインセット。<br>float配列または「\|」で区切られた文字列がcontentInsetに設定されます。<br>insetsと同じフォーマットです。 | |
| itemWeight | - | float | フローレイアウトでのアイテムサイジングの重み係数。デフォルトは1.0です。 | |
| layout | - | string | コレクションビューのレイアウトタイプ。デフォルトはUICollectionViewFlowLayoutの「Flow」です。 | |
| sections | - | JSON array | SwiftUI/Compose用のセクションベース設定（詳細は下記参照）。 | SwiftUI (7.1.2+), Compose |
| items | - | string/array | データソースバインディング。SwiftUI/ComposeではCollectionDataSourceにバインドされます。 | |
| cellClasses | - | JSON array | 自動登録用のセルクラス定義の配列。<br>各オブジェクトは「className」と「identifier」プロパティを持つ必要があります。 | UIKit, Compose (レガシー) |
| headerClasses | - | JSON array | 自動登録用のヘッダークラス定義の配列。<br>各オブジェクトは「className」と「identifier」プロパティを持つ必要があります。 | UIKit, Compose |
| footerClasses | - | JSON array | 自動登録用のフッタークラス定義の配列。<br>各オブジェクトは「className」と「identifier」プロパティを持つ必要があります。 | UIKit, Compose |

## Collectionのプロパティ

### 静的プロパティ
```swift
open class var viewClass: SJUICollectionView.Type
```
このプロパティは、createFromJSONメソッドでどのクラスを生成するかを決定するために使用されます。
SJUICollectionViewを継承したクラスを作成する際は、このプロパティでビューのクラスを定義してください。

### 継承されたプロパティ
SJUICollectionViewは、UICollectionViewとSJUIViewからすべてのプロパティを継承しています：
- レイアウト管理とフローレイアウト設定
- データソースとデリゲート機能
- セルの登録と再利用システム
- セクション管理（ヘッダー、フッター）
- スクロール位置とコンテンツ管理
- SJUIViewからのタッチとジェスチャー処理
- レイアウト制約の管理

## Collectionの関数

### イニシャライザー
```swift
required public init(frame: CGRect, collectionViewLayout layout: UICollectionViewLayout)
required public init?(coder aDecoder: NSCoder)
```
指定されたレイアウトでコレクションビューを適切にセットアップするカスタムイニシャライザー。

### 静的メソッド
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUICollectionView
```
このメソッドは、JSONファイルからコレクションビューが作成される際に呼び出されるファクトリメソッドです。<br>
SJUICollectionViewクラスを継承したクラスを作成する際は、このメソッドをオーバーライドしてください。

```swift
open class func getCollectionViewLayout(attr: JSON) -> UICollectionViewLayout
```
JSON属性に基づいてコレクションビューレイアウトを決定します。<br>
デフォルトの実装では、UICollectionViewFlowLayoutオブジェクトを返します。<br>
カスタムレイアウト実装を提供する場合は、このメソッドをオーバーライドしてください。

```swift
open class func getCollectionViewFlowLayout(attr: JSON) -> UICollectionViewFlowLayout
```
JSON属性に基づいてUICollectionViewFlowLayoutを設定して返します。<br>
getCollectionViewLayoutメソッド内で内部的に呼び出されます。<br>
フローレイアウトの動作とプロパティをカスタマイズする場合は、このメソッドをオーバーライドしてください。

### 自動セル登録
SJUICollectionViewは、セル、ヘッダー、フッターの登録を自動的に処理します：
- **セルクラス**: `cellClasses` JSON配列からクラスを登録
- **ヘッダークラス**: `headerClasses` JSON配列からヘッダークラスを登録
- **フッタークラス**: `footerClasses` JSON配列からフッタークラスを登録
- **モジュール解決**: 適切なクラス検索のためにバンドル名をモジュールプレフィックスとして使用
- **識別子マッピング**: クラス名を再利用識別子に自動的にマッピング

### データソースとデリゲートの統合
SJUICollectionViewは、UICollectionViewプロトコルとの自動統合を提供します：
- ターゲットがUICollectionViewDelegateに準拠している場合の自動デリゲート割り当て
- ターゲットがUICollectionViewDataSourceに準拠している場合の自動データソース割り当て
- すべての標準コレクションビューコールバックとメソッドのサポート
- `setTargetAsDelegate`と`setTargetAsDataSource`属性を通じて設定可能

### レイアウト設定
JSON属性を通じた高度なレイアウト設定：
- **フローレイアウト**: UICollectionViewFlowLayoutカスタマイズの完全サポート
- **アイテムサイジング**: itemWeightと自動サイジングを通じて設定可能
- **スペーシング制御**: 列と行のスペーシング設定
- **インセット管理**: 柔軟なインセット指定（文字列または配列形式）
- **スクロール方向**: 水平と垂直スクロールの両方をサポート

### 関連クラス

#### SJUICollectionViewCell
```swift
open class SJUICollectionViewCell: UICollectionViewCell, ViewHolder
```
ビューホルダー機能を持つコレクションビューセルのベースクラス。
- `public var _views: Dictionary<String, UIView>` - 簡単アクセス用のビュー辞書

#### SJUICollectionReusableView  
```swift
open class SJUICollectionReusableView: UICollectionReusableView, ViewHolder
```
ビューホルダー機能を持つコレクションビューヘッダーとフッターのベースクラス。
- `public var _views: Dictionary<String, UIView>` - 簡単アクセス用のビュー辞書

## SwiftUI専用機能 (7.1.2+)

### sections 属性
`sections` 属性は **SwiftUIモードでのみ利用可能** で、セクションベースの設定を提供します：

```json
{
  "type": "Collection",
  "items": "@{collectionData}",
  "sections": [
    {
      "header": "SectionHeaderView",
      "cell": "ProductCell", 
      "footer": "SectionFooterView",
      "columns": 3
    },
    {
      "cell": "CategoryCell",
      "columns": 2
    }
  ]
}
```

各セクションオブジェクトには以下を含めることができます：
- **header**: セクションヘッダーのビュー名（オプション）
- **cell**: このセクションのセルのビュー名
- **footer**: セクションフッターのビュー名（オプション）
- **columns**: このセクションのカラム数（グローバルの `columns` 属性を上書き）

### SwiftUIでのCollectionDataSource
SwiftUIモードでは、`items` 属性は単純な配列ではなく `CollectionDataSource` オブジェクトにバインドされます：

```swift
// ViewModelで
@Published var collectionData = CollectionDataSource()

// データでセクションを設定
let section1 = CollectionDataSection()
section1.cells = ("ProductCell", productDataArray)
section1.numberOfColumns = 3

let section2 = CollectionDataSection()
section2.header = ("SectionHeader", [["title": "カテゴリー"]])
section2.cells = ("CategoryCell", categoryDataArray)
section2.numberOfColumns = 2

collectionData.sections = [section1, section2]
```

**CollectionDataSection の構造:**
```swift
class CollectionDataSection {
    var header: (viewName: String, data: [[String: Any]])?
    var cells: (viewName: String, data: [[String: Any]])?
    var footer: (viewName: String, data: [[String: Any]])?
    var numberOfColumns: Int = 2
}
```

このアーキテクチャにより以下が可能になります：
- セクションごとに異なるセルタイプ
- セクションごとに可変のカラム数
- セクション固有のヘッダーとフッター
- 適切なSwiftUI更新による動的データバインディング

### UIKit と SwiftUI の違い

**UIKitのみの属性:**
- `cellClasses`: セル登録配列（UIKitはクラスベースの登録を使用）
- `headerClasses`: ヘッダー登録配列
- `footerClasses`: フッター登録配列
- `itemSize`: 固定サイズ設定
- `estimatedItemSize`: セルフサイジング設定

**SwiftUIのみの属性:**
- `sections`: セクションベースのレイアウト設定
- `items` は `CollectionDataSource` にバインド（単純な配列ではない）

### 継承されたメソッド
SJUICollectionViewは、UICollectionViewとSJUIViewからすべてのメソッドを継承しています：
- セル管理（`dequeueReusableCell`、`cellForItem`など）
- セクション管理（`numberOfSections`、`numberOfItemsInSection`など）
- レイアウト管理（`performBatchUpdates`、`reloadData`など）
- 選択処理（`selectItem`、`deselectItem`など）
- スクロール管理（`scrollToItem`、`setContentOffset`など）
- SJUIViewからのタッチとジェスチャー処理
- レイアウト制約の管理