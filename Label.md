# Label 
class: SJUILabel<br>
inherits: UILabel<br>

## Platform Support
- ✅ **UIKit**: Full support (All attributes available)
- ✅ **SwiftUI**: Full support (All attributes available through DynamicComponent)
- ✅ **Jetpack Compose**: Full support (Maps to Text composable)
- ✅ **Android XML**: Maps to `com.kotlinjsonui.views.KjuiTextView` (custom view with font support)

## Attributes for Label

| attribute name | UIKit | SwiftUI | Compose | XML | type in json | details | remarks |
|:---|:---:|:---:|:---:|:---:|:---|:---|:---|
| text | ✅ | ✅ | ✅ | ✅ | string | NSLocalizedString(text, comment:"") will be set to attributedText | |
| font | ✅ | ✅ | ⚠️ | ✅ | string | Font name for label | Compose uses fontWeight; XML: app:kjui_font_name |
| fontSize | ✅ | ✅ | ✅ | ✅ | float | Font size for label | XML: android:textSize (sp) |
| fontColor | ✅ | ✅ | ✅ | ✅ | string | NSAttributedStringKey.foregroundColor | XML: android:textColor |
| edgeInset | ✅ | ✅ | ❌ | ✅ | string/array | Text padding. Array [top, left, bottom, right] or string "top\|left\|bottom\|right" | XML: android:padding |
| lines | ✅ | ✅ | ✅ | ✅ | integer | label.numberOfLines (0 = unlimited) | maxLines in Compose; XML: android:maxLines |
| lineBreakMode | ✅ | ✅ | ❌ | ✅ | string | Line break mode: Char, Clip, Word, Head, Middle, Tail | XML: android:ellipsize |
| textAlign | ✅ | ✅ | ✅ | ✅ | string | Text alignment: Left, Right, Center | XML: android:textAlignment |
| underline | ✅ | ✅ | ✅ | ❌ | JSON | Underline styling. See [underline attributes](#underline) | |
| strikethrough | ✅ | ✅ | ✅ | ❌ | JSON | Strikethrough styling. See [strikethrough attributes](#strikethrough) | |
| lineHeightMultiple | ✅ | ✅ | ✅ | ❌ | float | Line height multiplier | |
| textShadow | ✅ | ✅ | ✅ | ❌ | string | Shadow with color, offset, blur | |
| partialAttributes | ✅ | ✅ Dynamic | ✅ | ❌ | array | Partial text styling. See [partialAttributes](#partialAttributes) | Dynamic mode only |
| highlightAttributes | ✅ | ✅ Dynamic | ❌ | ❌ | JSON | Attributes when selected | Dynamic mode only |
| highlightColor | ✅ | ✅ Dynamic | ❌ | ❌ | string | Font color when selected | Dynamic mode only |
| hintAttributes | ✅ | ✅ Dynamic | ❌ | ❌ | JSON | Hint text attributes | Dynamic mode only |
| hintColor | ✅ | ✅ Dynamic | ❌ | ❌ | string | Hint text color | Dynamic mode only |
| autoShrink | ✅ | ✅ | ❌ | ❌ | boolean | Auto adjust font size to fit | |
| minimumScaleFactor | ✅ | ✅ | ❌ | ❌ | float | Minimum scale when autoShrink is true | |
| onclick | ✅ | ✅ | ❌ | ✅ | string | Tap gesture selector | Use Button in Compose; XML: android:onClick |
| linkable | ✅ | ✅ Dynamic | ✅ | ✅ | boolean | Make URLs clickable | Dynamic mode only; XML: android:autoLink |
| hint | ✅ | ✅ | ❌ | ✅ | string | Placeholder text when empty | XML: android:hint |
### <a name="underline">Attributes for underline</a>
| attribute name | data type <br>in constraint info | type in<br> json | details | remarks |
|:---|:---|:---|:---|:---
| lineStyle | - | string | NSAttributedStringKey.underlineStyle. list is below.<br>Single: NSUnderlineStyle.styleSingle<br>Double: NSUnderlineStyle.styleDouble<br>Thick: NSUnderlineStyle.styleThick<br>None: NSUnderlineStyle.styleNone<br>Default is NSUnderlineStyle.styleSingle | |
| color | - | string | NSAttributedStringKey.underlineColor. | |
| lineOffset | - | string | NSAttributedStringKey.baselineOffset. | |
### <a name="strikethrough">Attributes for strikethrough</a>
| attribute name | data type <br>in constraint info | type in<br> json | details | remarks |
|:---|:---|:---|:---|:---
| lineStyle | - | string | NSAttributedStringKey.strikethroughStyle. list is below.<br>Single: NSUnderlineStyle.styleSingle<br>Double: NSUnderlineStyle.styleDouble<br>Thick: NSUnderlineStyle.styleThick<br>None: NSUnderlineStyle.styleNone<br>Default is NSUnderlineStyle.styleSingle | |
| color | - | string | NSAttributedStringKey.strikethroughColor. | |
### <a name="partialAttributes">Attributes for partialAttributes</a>
| attribute name | data type <br>in constraint info | type in<br> json | details | remarks |
|:---|:---|:---|:---|:---
| font | - | string | Font name for label. | |
| fontSize | - | float | Font size for label. | |
| fontColor | - | string | NSAttributedStringKey.foregroundColor. | |
| lineSpacing | - | float | paragraphStyle.lineSpacing. | |
| lineHeightMultiple | - | float | paragraphStyle.lineHeightMultiple. | |
| lineBreakMode | - | string | label.lineBreakMode. Options are:<br>Char: NSLineBreakMode.byCharWrapping<br>Clip: NSLineBreakMode.byClipping<br>Word: NSLineBreakMode.byWordWrapping<br>Head: NSLineBreakMode.byTruncatingHead<br>Middle: NSLineBreakMode.byTruncatingMiddle<br>Tail: NSLineBreakMode.byTruncatingTail | |
| textAlign | - | string | paragraphStyle.alignment. Options are:<br>Left: NSTextAlignment.left<br>Right: NSTextAlignment.right<br>Center: NSTextAlignment.center | |
| underline | - | JSON | JSON for underline. Available attributes are [here](#underline) | |
| textShadow | - | string | NSAttributedStringKey.shadow. Available keys are:<br>color: shadowColor (hexstring)<br>offset: shadowOffset.x for first value and shadowOffset.y for second value (float array)<br>blur: shadowBlurRadius (float) | |
| range | - | JSON array | attributes above will be applied to range defined here. You can also add onclick event to the text in range. | |

## Using partialAttributes with binding_builder

You can dynamically bind values to partialAttributes ranges using the `@{}` syntax:

### Example 1: Dynamic Range with Data Binding

```json
{
  "type": "Label",
  "id": "price_label",
  "text": "Total: $99.99 (Save 20%)",
  "data": [
    {
      "name": "priceStart",
      "class": "Int",
      "defaultValue": 7
    },
    {
      "name": "priceEnd",
      "class": "Int",
      "defaultValue": 13
    }
  ],
  "partialAttributes": [
    {
      "fontColor": "#FF0000",
      "fontSize": 20,
      "font": "bold",
      "range": ["@{priceStart}", "@{priceEnd}"]
    },
    {
      "fontColor": "#00AA00",
      "fontSize": 14,
      "range": [15, 24]
    }
  ]
}
```

This generates binding code that updates the range dynamically:
```swift
priceLabel?.partialAttributesJSON?[0]["range"][0] = JSON(priceStart)
priceLabel?.partialAttributesJSON?[0]["range"][1] = JSON(priceEnd)
```

### Example 2: Complex Partial Attributes

```json
{
  "type": "Label",
  "id": "terms_label",
  "text": "By clicking agree, you accept our Terms of Service and Privacy Policy",
  "fontSize": 14,
  "fontColor": "#333333",
  "data": [
    {
      "name": "termsStart",
      "class": "Int",
      "defaultValue": 33
    },
    {
      "name": "termsEnd",
      "class": "Int",
      "defaultValue": 49
    },
    {
      "name": "privacyStart",
      "class": "Int",
      "defaultValue": 54
    },
    {
      "name": "privacyEnd",
      "class": "Int",
      "defaultValue": 68
    }
  ],
  "partialAttributes": [
    {
      "fontColor": "#0066CC",
      "underline": {
        "lineStyle": "Single",
        "color": "#0066CC"
      },
      "range": ["@{termsStart}", "@{termsEnd}"],
      "onclick": "openTerms"
    },
    {
      "fontColor": "#0066CC",
      "underline": {
        "lineStyle": "Single",
        "color": "#0066CC"
      },
      "range": ["@{privacyStart}", "@{privacyEnd}"],
      "onclick": "openPrivacy"
    }
  ]
}
```

### Example 3: Highlight Search Results

```json
{
  "type": "Label",
  "id": "search_result_label",
  "text": "Swift is a powerful and intuitive programming language",
  "binding_group": ["search"],
  "data": [
    {
      "name": "searchResultRanges",
      "class": "[Int]",
      "defaultValue": []
    }
  ],
  "partialAttributes": [
    {
      "fontColor": "#FF6600",
      "backgroundColor": "#FFFF00",
      "range": "@{searchResultRanges}"
    }
  ]
}
```

In your ViewController:
```swift
// Update search highlights
_binding.searchResultRanges = [0, 5, 35, 46]  // Highlights "Swift" and "programming"
_binding.invalidateSearch()
```

### Notes on partialAttributes with Binding

- The `range` array can contain either static numbers or dynamic bindings using `@{}`
- When using `@{}` in range, the variable should be of type `Int` or `[Int]`
- The binding updates the `partialAttributesJSON` property, which is then applied when the text is rendered
- You can mix static and dynamic values in the same partialAttributes array
## Properties for Label

### Static Properties
```swift
open class var viewClass: SJUILabel.Type
```
This property will be used to decide which class to inflate with createFromJSON method.
You should define the view's class on this property when you create classes inherite SJUILabel.

```swift
static var defaultLinkColor: UIColor
```
Default color for links (blue). Used when linkable is true and no color is specified.

```swift
static var verticalAdjustmentByFonts: [String:CGFloat]
```
Font-specific vertical adjustments dictionary for fine-tuning text positioning per font.

### Instance Properties
```swift
public var hint: String?
```
Placeholder text displayed when main text is empty. Explanation is in Attributes table.

```swift
public var selected: Bool
```
Selection state that determines which attributes to use (normal or highlighted).

```swift
public var attributes: [NSAttributedString.Key:NSObject]!
```
This property stores label's attributes for normal state. When you want to set attributedText, call applyAttributedText instead of setting attributedText directly.<br>This property will be used to create attributed text.

```swift
public var highlightAttributes: [NSAttributedString.Key:NSObject]!
```
Attributes used when applyAttributedText is called and the label is selected.

```swift
public var hintAttributes: [NSAttributedString.Key:NSObject]?
```
Text attributes for hint text when hint is displayed.

```swift
public var partialAttributesJSON: [JSON]?
```
JSON-based partial text styling configuration. Stores the partial attributes defined in JSON.

```swift
public var linkable: Bool
```
When this property is true, URLs in the text will be automatically detected and made clickable.

```swift
public var touchedURL: URL?
```
The URL that was touched in linkable text. Available after a link is tapped.

```swift
public var linkedRanges: [[String:Any]]
```
Array of linked text ranges with their associated actions and properties.

```swift
public weak var touchDelegate: UIViewTapDelegate?
```
Delegate for handling touch events on the label.

```swift
public weak var linkHandleDelegate: NSObject?
```
Object to handle link click events when linkable is enabled.

```swift
public var padding: UIEdgeInsets
```
Internal padding for text rendering. Spaces between text and its frame.

### Override Properties
```swift
override var intrinsicContentSize: CGSize { get }
```
Content size calculation including padding adjustments.

```swift
override var alignmentRectInsets: UIEdgeInsets { get }
```
Alignment rectangle insets for proper layout alignment.

## Functions for Label

### Static Methods
```swift
public class func createFromJSON(attr: JSON, target: Any, views: inout [String: UIView]) -> SJUILabel
```
Factory method called when the label is created from JSON file.<br>
Override this method when you create classes inheriting from SJUILabel class.

### Instance Methods
```swift
open func applyAttributedText(_ text: String!)
```
Call this method to set attributedText with proper attribute handling.<br>
- Uses `attributes` for normal state
- Uses `highlightAttributes` when selected is true
- Uses `hintAttributes` when text is empty and hint is provided
- Handles partial attributes from `partialAttributesJSON`

```swift
open func applyLinkableAttributedText(_ text: String!, withColor color: UIColor = defaultLinkColor)
```
Call this method to set attributedText with automatic link detection and styling.<br>
URLs in the text will be made clickable with the specified color.

```swift
func characterIndexAtPoint(_ touchPoint: CGPoint) -> Int?
```
Returns the character index at the specified touch point. Used for handling touches on specific text ranges.

### Override Methods
```swift
override func drawText(in rect: CGRect)
```
Custom text drawing implementation that applies padding and handles special rendering.

```swift
override func sizeThatFits(_ size: CGSize) -> CGSize
```
Size calculation that includes padding in the final size.

```swift
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?)
override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?)
```
Touch handling methods for link detection and tap events.

```swift
override func onBeginTap()
override func onEndTap()
```
Custom touch begin and end handling inherited from SJUIView.

### Event Handlers
```swift
@objc func onLinkTap(_ sender: UITapGestureRecognizer)
```
Handles tap events on clickable links when linkable is enabled.