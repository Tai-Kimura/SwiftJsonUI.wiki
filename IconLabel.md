# IconLabel 
class: SJUILabelWithIcon<br>
inherites: SJUIView<br>

## Platform Support
- ✅ **UIKit**: Full support (All attributes available)
- ✅ **SwiftUI**: Full support (Maps to Label or HStack/VStack with Image and Text)

## Attributes for IconLabel

| attribute name | UIKit | SwiftUI | type in json | details | remarks |
|:---|:---:|:---:|:---|:---|:---|
| text | ✅ | ✅ | string | NSLocalizedString(text, comment:"") will be set to attributedText | |
| iconPosition | ✅ | ✅ | string | Icon position: Left, Right, Top, Bottom | |
| font | ✅ | ✅ | string | Font name for label | |
| fontSize | ✅ | ✅ | float | Font size for label | |
| fontColor | ✅ | ✅ | string | NSAttributedStringKey.foregroundColor | |
| textShadow | ✅ | ✅ Dynamic | string | Text shadow with color, offset, blur | Dynamic mode only |
| selectedFontColor | ✅ | ✅ Dynamic | string | Font color for selected state | Dynamic mode only |
| icon_on | ✅ | ✅ | string | Image name for selected state | |
| icon_off | ✅ | ✅ | string | Image name for normal state | |
| iconMargin | ✅ | ✅ Dynamic | float | Space between icon and label | Dynamic mode only |
| iconSize | ✅ | ✅ | array | Icon size [width, height] | |
| onclick | ✅ | ✅ | string | Tap gesture selector | |
| selected | ✅ | ✅ | boolean/string | Selected state. Can be boolean or @{variableName} | |
| enabled | ✅ | ✅ | boolean/string | view.isEnabled. Can be boolean or @{variableName} | |

## Properties for IconLabel
```swift
public var label: SJUILabel!
```
label. 
```swift
public var iconView: UIImageView!
```
imageView for displaying icon. 
```swift
public var iconOn: UIImage!
```
image for state selected. 
```swift
public var iconOff: UIImage!
```
image for state normal. 
```swift
public var fontColor: UIColor!
```
fontColor for state normal. 
```swift
public var selectedFontColor: UIColor!
```
fontColor for state selected. 
```swift
 public var isSelected: Bool = false
```
selection state. 
## Functions for Label
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUILabelWithIcon
```
This method will be called when it's created from json file.<br>
Override This method when you create classes inherite SJUILabelWithIcon class.