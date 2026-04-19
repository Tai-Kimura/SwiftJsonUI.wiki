[🇺🇸 English](View) | [🇯🇵 日本語](View-ja)

# View 
class: SJUIView<br>
inherits: UIView<br>
child classes: [[GradientView\|GradientView]], [[SJUISelectBox\|SelectBox]]

## View の属性
| 属性名 | UIKit | SwiftUI | Compose | XML | jsonでの型 | 詳細 | 備考 |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| orientation | ✅ | ✅ | ✅ | ✅ | string | ビューの向き。<br>この属性には「vertical」と「horizontal」の2つのタイプがあります。<br>この属性が定義されると、Androidの「Linear Layout」のように動作します。 | XML: android:orientation |
| direction | ✅ | ✅ | ✅ | ❌ | string | ビューのレイアウト方向。<br>この属性は「orientation」が定義されている場合にのみ有効です。<br>この属性には5つのタイプがあります：vertical用 - 「topToBottom」、「bottomToTop」；horizontal用 - 「leftToRight」、「rightToLeft」；「none」はデフォルトで、方向なしを意味します。<br>orientationが「vertical」の場合は「topToBottom」が、「horizontal」の場合は「leftToRight」がデフォルトに設定されます。| |
| gravity | ✅ | ✅ | ✅ | ✅ | string | ビューの重力。<br>この属性には6つのタイプがあります：vertical用 - 「top」、「bottom」、「centerVertical」；horizontal用 - 「left」、「right」、「centerHorizontal」。<br>縦方向の重力はビューのorientationがhorizontalの場合にのみ機能し、横方向の重力はビューのorientationがverticalの場合に機能します。子要素の属性（alignTop、alignBottom、alignLeft、alignRight、centerVertical、centerHorizontal）で、このビューの子要素の重力をオーバーライドできます。| XML: android:gravity |
| highlightBackground | ✅ | ✅ | ❌ | ❌ | string | ビューがハイライトされたときにbackgroundColorがこの色に変更されます。 | Dynamic mode only |
| highlighted | ✅ | ✅ | ❌ | ❌ | boolean | view.highlighted。| Dynamic mode only |
| canTap | ✅ | ✅ | ✅ | ✅ | boolean | view.canTap。<br>「onclick」属性が定義されている場合、ビューがタップされるとビューの背景色がtapBackground色に変更されます。<br>この属性を「false」に設定して、ビューの背景色変更を防ぐことができます。 | XML: android:clickable |
| onclick | ✅ | ✅ | ✅ | ✅ | string | この属性でonclickイベントを定義できます。この属性で作成されたセレクターがUITapGestureRecognizerに設定され、UITapGestureRecognizerがビューに追加されます。 | XML: android:onClick |
| events | ✅ | ✅ | ❌ | ❌ | dictionary | この属性でイベントを定義できます。<br>この属性で作成されたセレクターが各イベントのUIGestureRecognizerに設定され、UIGestureRecognizerがビューに追加されます。<br>イベントのタイプには「eventType」キーを、Selectorには「selector」キーを使用します。<br>eventTypeがswipeの場合、「directions」キーで方向を定義する必要があります。directionsキーには文字列の配列を提供します。<br>利用可能な文字列：「up」、「down」、「left」、「right」<br>eventTypeリスト：<br>onclick: UITapGestureRecognizer<br>onlongtap: UILongPressGestureRecognizer<br>pan: UIPanGestureRecognizer<br>swipe: UISwipeGestureRecognizer<br>rotation: UIRotationGestureRecognizer | Dynamic mode only |
| touchDisabledState | ✅ | ✅ | ❌ | ❌ | string | このビューとその子ビューのタッチ処理動作を制御します。<br>**"none"** (デフォルト): 通常のタッチ処理<br>**"onlyMe"**: このビューのみタッチを無効化、子ビューはタッチ可能のまま<br>**"viewsWithoutTouchEnabled"**: `userInteractionEnabled=true`の子ビューのみタッチイベントを受信<br>**"viewsWithoutInList"**: `touchEnabledViewIds`で指定された子ビューのみタッチイベントを受信 | Dynamic mode only |
| touchEnabledViewIds | ✅ | ✅ | ❌ | ❌ | string array | touchDisabledStateが「viewsWithoutInList」の場合にタッチが有効のままにするビューIDのリスト。touchDisabledStateが「viewsWithoutInList」の場合のみ適用されます | Dynamic mode only |
| safeAreaInsetPositions | ✅ | ✅ | ✅ | ✅ | string array | SafeAreaViewタイプ専用。どの辺にセーフエリアインセットを適用するかを制御します。デフォルトは[「all」]です。 | SafeAreaView only; XML: KjuiSafeAreaView |

## View のプロパティ
```swift
open class var viewClass: SJUIView.Type
```
このプロパティは、createFromJSONメソッドでどのクラスをインフレートするかを決定するために使用されます。
SJUIViewを継承するクラスを作成する際は、このプロパティでビューのクラスを定義する必要があります。
```swift
open class var canTap: Bool
```
説明は属性テーブルをご覧ください。
```swift
open class var highlighted: Bool
```
説明は属性テーブルをご覧ください。
```swift
open class var orientation: SJUIView.Orientation
```
説明は属性テーブルをご覧ください。
このプロパティを変更した後は、ビューの制約を適用するためにresetConstraintInfoメソッドを呼び出す必要があります。
```swift
open class var direction: SJUIView.Direction
```
説明は属性テーブルをご覧ください。
このプロパティを変更した後は、ビューの制約を適用するためにresetConstraintInfoメソッドを呼び出す必要があります。
```swift
open class var gravity: SJUIView.Gravity
```
説明は属性テーブルをご覧ください。
このプロパティを変更した後は、ビューの制約を適用するためにresetConstraintInfoメソッドを呼び出す必要があります。

## View の関数
```swift
open override func didAddSubview(_ subview: UIView)
```
UIViewから継承。<br>
このメソッドはサブビューが追加されたときに呼び出されます。<br>
このメソッドが呼び出されると、resetConstraintInfoが呼び出されます。
```swift
public func addSubViewWith(json: JSON, target: Any, withCreatorClass creator: SJUIViewCreator.Type = SJUIViewCreator.self)
```
コードからJSONファイルで作成されたサブビューを追加したい場合は、このメソッドを使用します。<br>
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUIView
```
このメソッドは、JSONファイルから作成される際に呼び出されます。<br>
SJUIViewクラスを継承するクラスを作成する際は、このメソッドをオーバーライドしてください。

## TouchDisabledState 実装例

### 例1: 基本的なtouchDisabledStateの使用
```json
{
  "type": "View",
  "id": "container",
  "width": "matchParent",
  "height": "matchParent",
  "touchDisabledState": "onlyMe",
  "background": "#CCCCCC",
  "child": [
    {
      "type": "Button",
      "id": "button1",
      "width": 100,
      "height": 50,
      "text": "クリック可能",
      "onclick": "buttonTapped"
    }
  ]
}
```
この例では、コンテナビューはタップできませんが、内部のボタンはクリック可能のままです。

### 例2: touchEnabledViewIdsの使用
```json
{
  "type": "View",
  "id": "parentView",
  "width": "matchParent",
  "height": "matchParent",
  "touchDisabledState": "viewsWithoutInList",
  "touchEnabledViewIds": ["allowedButton", "allowedLabel"],
  "background": "#EEEEEE",
  "child": [
    {
      "type": "Button",
      "id": "allowedButton",
      "width": 120,
      "height": 50,
      "text": "許可",
      "onclick": "allowedButtonTapped"
    },
    {
      "type": "Button",
      "id": "blockedButton",
      "width": 120,
      "height": 50,
      "text": "ブロック",
      "onclick": "blockedButtonTapped"
    },
    {
      "type": "Label",
      "id": "allowedLabel",
      "width": "wrapContent",
      "height": "wrapContent",
      "text": "クリック可能ラベル",
      "onclick": "labelTapped"
    }
  ]
}
```
「allowedButton」と「allowedLabel」のみがタッチイベントを受信します。「blockedButton」はタッチに反応しません。

### 例3: データバインディングでの条件付きタッチ有効化
```json
{
  "type": "View",
  "id": "conditionalView",
  "width": "matchParent",
  "height": 200,
  "data": [
    {
      "name": "isInteractionEnabled",
      "class": "Bool",
      "defaultValue": true
    },
    {
      "name": "enabledViewIds",
      "class": "[String]",
      "defaultValue": []
    }
  ],
  "touchDisabledState": "@{isInteractionEnabled ? 'none' : 'viewsWithoutInList'}",
  "touchEnabledViewIds": "@{enabledViewIds}",
  "background": "#F0F0F0",
  "child": [
    {
      "type": "Button",
      "id": "controlButton",
      "width": 150,
      "height": 50,
      "text": "インタラクション切替",
      "onclick": "toggleInteraction"
    },
    {
      "type": "Button",
      "id": "actionButton",
      "width": 120,
      "height": 50,
      "text": "アクション",
      "onclick": "performAction"
    }
  ]
}
```
この例では、データバインディングを使用してタッチ動作を動的に制御する方法を示しています。

### Swift実装例
```swift
class ViewController: UIViewController {
    @IBOutlet weak var containerView: UIView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupTouchControlledView()
    }
    
    func setupTouchControlledView() {
        let jsonString = """
        {
            "type": "View",
            "id": "touchControlledContainer",
            "width": "matchParent",
            "height": 300,
            "touchDisabledState": "viewsWithoutInList",
            "touchEnabledViewIds": ["enabledButton"],
            "background": "#E8E8E8",
            "child": [
                {
                    "type": "Button",
                    "id": "enabledButton",
                    "width": 140,
                    "height": 50,
                    "text": "有効",
                    "onclick": "enabledButtonTapped"
                },
                {
                    "type": "Button",
                    "id": "disabledButton", 
                    "width": 140,
                    "height": 50,
                    "text": "無効",
                    "onclick": "disabledButtonTapped"
                }
            ]
        }
        """
        
        if let jsonData = jsonString.data(using: .utf8),
           let json = try? JSON(data: jsonData) {
            let createdView = SJUIViewCreator.viewFromJSON(json, target: self)
            containerView.addSubview(createdView)
            createdView.translatesAutoresizingMaskIntoConstraints = false
            NSLayoutConstraint.activate([
                createdView.topAnchor.constraint(equalTo: containerView.topAnchor),
                createdView.leadingAnchor.constraint(equalTo: containerView.leadingAnchor),
                createdView.trailingAnchor.constraint(equalTo: containerView.trailingAnchor),
                createdView.heightAnchor.constraint(equalToConstant: 300)
            ])
        }
    }
    
    @objc func enabledButtonTapped() {
        print("有効ボタンがタップされました")
    }
    
    @objc func disabledButtonTapped() {
        print("touchDisabledStateにより、これは呼び出されません")
    }
}
```

### 動的なtouchDisabledState制御

現在、`touchDisabledState`はデータバインディング構文`@{}`を使って動的に制御できますが、`binding_builder`にはこの属性に対する専用のハンドラー実装はありません。Swiftコードから`touchDisabledState`を動的に変更する必要がある場合は、以下の方法があります：

1. **ビューに直接アクセスしてプロパティを変更:**
```swift
if let containerView = view.findViewWithId("container") as? SJUIView {
    containerView.touchDisabledState = .viewsWithoutInList
    containerView.touchEnabledViewIds = ["newAllowedButton"]
}
```

2. **変更後にinvalidateメソッドを使ってレイアウトを更新:**
```swift
// touchDisabledStateやtouchEnabledViewIdsを変更した後
containerView.setNeedsLayout()
containerView.layoutIfNeeded()
```

3. **カスタムハンドラーサポートの追加を検討:**
```ruby
# これは将来view_binding_handler.rbに追加できるかもしれません：
when "touchDisabledState"
  @binding_content << "        #{view_name}?.touchDisabledState = TouchDisabledState(rawValue: #{value}) ?? .none\n"
  true
when "touchEnabledViewIds"
  @binding_content << "        #{view_name}?.touchEnabledViewIds = #{value}\n"
  true
```

**注意:** binding_builderを通じた完全な動的制御には、`view_binding_handler.rb`ファイルでのカスタムハンドラー実装が必要です。
```