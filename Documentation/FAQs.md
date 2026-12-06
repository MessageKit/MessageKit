# MessageKit Frequently Asked Questions

- [Why doesn't the `MessageInputBar` appear in my controller?](#why-doesnt-the-messageinputbar-appear-in-my-controller)
- [How can I remove the `AvatarView` from the cell?](#how-can-i-remove-the-avatarview-from-the-cell)
- [How can I move the `AvatarView` to prevent it from overlapping text in the `MessageBottomLabel` or `CellTopLabel`?](#how-can-i-move-the-avatarview-to-prevent-it-from-overlapping-text-in-the-messagebottomlabel-or-celltoplabel)
- [How can I dismiss the keyboard?](#how-can-i-dismiss-the-keyboard)
- [How can I get a reference to the `MessageType` in the `MessageCellDelegate` methods?](#how-can-i-get-a-reference-to-the-messagetype-in-the-messagecelldelegate-methods)
- [Why is `didTapMessage(in:)` not called when I tap a photo or video message?](#why-is-didtapmessagein-not-called-when-i-tap-a-photo-or-video-message)
- [Animations are laggy/Scrolling is not smooth/General poor performance](#animations-are-laggyscrolling-is-not-smoothgeneral-poor-performance)
- [How can I use MessageKit with SwiftUI](#how-can-i-use-messagekit-with-swiftui)
- [How can I change the zoom level of a location message?](#how-can-i-change-the-zoom-level-of-a-location-message)
- [Why are the buttons in my custom cell slow to highlight?](#why-are-the-buttons-in-my-custom-cell-slow-to-highlight)
- [How can I scroll to the newest message?](#how-can-i-scroll-to-the-newest-message)
- [How can I change the alignment of the message top and bottom labels?](#how-can-i-change-the-alignment-of-the-message-top-and-bottom-labels)
- [How can I change the padding inside a text message bubble?](#how-can-i-change-the-padding-inside-a-text-message-bubble)
- [How can I add space between the keyboard and the input bar?](#how-can-i-add-space-between-the-keyboard-and-the-input-bar)
- [How can I show a link with a custom title?](#how-can-i-show-a-link-with-a-custom-title)
- [How can I respond only to taps on the text of the message top label?](#how-can-i-respond-only-to-taps-on-the-text-of-the-message-top-label)

## Why doesn't the `MessageInputBar` appear in my controller?

If you're using the `MessagesViewController` as a child view controller then
you have to call `becomeFirstResponder()` on your view controller. The
reason is because the `MessageInputBar` is the `inputAccessoryView` of the
`MessagesViewController`. This means that it is not in the view hierarchy of
`MessagesViewController`'s root view.

```Swift
class ParentVC: UIViewController {
    override func viewDidLoad() {
       super.viewDidLoad()
       let childVC = MessagesViewController()
       addChildViewController(childVC)
       self.view.addSubview(childVC.view)
       childVC.didMove(toParentViewController:self)
       self.becomeFirstResponder()
    }
}
```

## How can I remove the `AvatarView` from the cell?

You can set the `AvatarView` to hidden through the `configureAvatarView(_:AvatarView,for:MessageType,at:IndexPath,in:MessagesCollectionView)` method of `MessagesDisplayDelegate`.

```Swift
func configureAvatarView(_ avatarView: AvatarView, for message: MessageType, at indexPath: IndexPath, in messagesCollectionView: MessagesCollectionView) {
  avatarView.isHidden = true
}
```

If you would also like to remove the space the `AvatarView` occupies, you have to change the properties
`outgoingAvatarSize` or `incomingAvatarSize` of the `CellSizeCalculator` object for the respective message to `CGSize.zero` in
`viewDidLoad`.

```Swift
if let layout = messagesCollectionView.collectionViewLayout as? MessagesCollectionViewFlowLayout {
  layout.textMessageSizeCalculator.outgoingAvatarSize = .zero
  layout.textMessageSizeCalculator.incomingAvatarSize = .zero
}
```

If you would like to remove the space the `AvatarView` occupies from all `CellSizeCalculator`s there are
convenience methods so that you do not have to specify it for each `CellSizeCalculator` on `MessagesCollectionViewFlowLayout`.

```Swift
if let layout = messagesCollectionView.collectionViewLayout as? MessagesCollectionViewFlowLayout {
  layout.setMessageIncomingAvatarSize(.zero)
  layout.setMessageOutgoingAvatarSize(.zero)
}
```

## How can I move the `AvatarView` to prevent it from overlapping text in the `MessageBottomLabel` or `CellTopLabel`?

If you have resized the `AvatarView` to be larger than the default size in MessageKit then you may notice that the
`AvatarView` overlaps text either in the `MessageBottomLabel` or `CallTopLabel`. MessageKit allows the `AvatarView`
to overlap this text on purpose so that users can create more complex layouts that fit their needs.

If you would like to move the `AvatarView`, there are convenience methods that allow you to change the horizontal or
vertical positioning of the `AvatarView` for both incoming and outgoing messages.

```Swift
if let layout = messagesCollectionView.collectionViewLayout as? MessagesCollectionViewFlowLayout {
    // set the vertical position of the Avatar for incoming messages so that the bottom of the Avatar
    // aligns with the bottom of the Message
    layout.setMessageIncomingAvatarPosition(.init(vertical: .messageBottom))

    // set the vertical position of the Avatar for outgoing messages so that the bottom of the Avatar
    // aligns with the `cellBottom`
    layout.setMessageOutgoingAvatarPosition(.init(vertical: .cellBottom))
}
```

There are other options provided as well so take a look at the `AvatarPosition` struct to see what they are.

## How can I dismiss the keyboard?

The `MessagesViewController` needs to resign the first responder.

```Swift
let controller = MessagesViewController()
controller.resignFirstResponder()
```

## How can I get a reference to the `MessageType` in the `MessageCellDelegate` methods?

You can use `UICollectionView`'s method `indexPath(for: UICollectionViewCell)` to get the
`IndexPath` for the `MessageCollectionViewCell` argument. Using this `IndexPath`, you can
then get the `MessageType` for this cell through the `MessagesDataSource` method
`messageForItem(at:IndexPath,in:MessagesCollectionView)`.

```Swift
func didTapMessage(in cell: MessageCollectionViewCell) {
    guard let indexPath = messagesCollectionView.indexPath(for: cell) else { return }
    guard let messagesDataSource = messagesCollectionView.messagesDataSource else { return }
    let message = messagesDataSource.messageForItem(at: indexPath, in: messagesCollectionView)
}
```

## Why is `didTapMessage(in:)` not called when I tap a photo or video message?

`MessageCellDelegate.didTapMessage(in:)` is called for a tap inside the message bubble that no more specific
method handles. Some cells handle part of the bubble themselves:

- A tap on the image of a photo or video message calls `didTapImage(in:)`.
- A tap on, or just around, the play button of an audio message calls `didTapPlayButton(in:)`.
- A tap on a detected URL, phone number, date, address, mention, hashtag or custom pattern in a text message calls
  the matching `MessageLabelDelegate` method, such as `didSelectURL(_:)`.

Implement `didTapImage(in:)` to respond to taps on photo and video messages, for example to show the image full
screen or play the video.

```Swift
func didTapImage(in cell: MessageCollectionViewCell) {
    guard let indexPath = messagesCollectionView.indexPath(for: cell) else { return }
    let message = messageForItem(at: indexPath, in: messagesCollectionView)
    guard case .photo(let mediaItem) = message.kind else { return }
    // Present mediaItem.image or load mediaItem.url
}
```

## Animations are laggy/Scrolling is not smooth/General poor performance

In general, if you're experiencing performance issues, you should look through the implementation of your MessageKit delegate methods like `var currentSender`, etc to find any expensive/blocking method calls or operations. Some delegate methods are called many times per message rendered and thus if their implementations are not efficient then performance can significantly degrade. Avoid doing blocking activities like synchronous database lookups, keychain access, networking, etc. in your MessageKit delegate methods. You should instead cache what you need.

## How can I use MessageKit with SwiftUI?

MessageKit support of SwiftUI is experimental at best and there is no active work being done on adding more support

## How can I change the zoom level of a location message?

The map image of a location message comes from an `MKMapSnapshotter`. The region it shows is centered on the
message's coordinate and sized by the `span` of the `LocationMessageSnapshotOptions` that your
`MessagesDisplayDelegate` returns from `snapshotOptionsForLocation(message:at:in:)`. A smaller span zooms in and
a larger span zooms out.

```Swift
func snapshotOptionsForLocation(message: MessageType, at indexPath: IndexPath, in messagesCollectionView: MessagesCollectionView) -> LocationMessageSnapshotOptions {
  // Roughly 1 km across, a street level view
  LocationMessageSnapshotOptions(span: MKCoordinateSpan(latitudeDelta: 0.01, longitudeDelta: 0.01))
}
```

To size the region in meters instead of degrees, take the span from an `MKCoordinateRegion`.

```Swift
let region = MKCoordinateRegion(center: location.coordinate, latitudinalMeters: 500, longitudinalMeters: 500)
return LocationMessageSnapshotOptions(span: region.span)
```

The same options also control `showsBuildings`, `showsPointsOfInterest` and the `scale` of the snapshot. The
`AdvancedExampleViewController` in the example app shows a complete implementation.

## Why are the buttons in my custom cell slow to highlight?

`MessagesCollectionView` adds a tap gesture recognizer that forwards taps to its cells, which then call your
`MessageCellDelegate`. That recognizer sets `delaysTouchesBegan` to `true`, so a `UIButton` or other control in
a custom cell only sees the touch once the recognizer has failed, which shows up as a delayed highlight.

The recognizer is exposed as `messageTapGestureRecognizer`, and it carries the
`MessagesCollectionView.messageTapGestureRecognizerName` name, so you can change it or remove it.

```Swift
override func viewDidLoad() {
  super.viewDidLoad()
  messagesCollectionView.messageTapGestureRecognizer?.delaysTouchesBegan = false
}
```

If you remove it, the `MessageCellDelegate` tap methods such as `didTapMessage(in:)` and `didTapAvatar(in:)` are no
longer called.

## How can I scroll to the newest message?

`MessagesCollectionView` has two methods for it, which differ in where they stop.

- `scrollToLastItem(at:animated:)` scrolls the last cell into view. With the default `.bottom` position the bottom
  of that cell lines up with the bottom of the visible area, so the `sectionInset.bottom` of the layout stays below
  it, out of view.
- `scrollToBottom(animated:)` scrolls to the very end of the content, past that section inset, so no gap is left
  below the newest message.

```Swift
func insertMessage(_ message: MockMessage) {
  messages.append(message)
  messagesCollectionView.reloadData()
  messagesCollectionView.scrollToBottom(animated: true)
}
```

Call either one after the collection view knows about the new message, for example after `reloadData()` or in the
completion of `performBatchUpdates(_:completion:)`. To show the newest message when the conversation opens, call it
without animation once the first messages have loaded, as `loadFirstMessages()` in the `ChatViewController` of the
example app does.

`MessagesViewController` calls `scrollToLastItem(at:animated:)` itself when the height of the input bar changes,
unless `maintainPositionOnInputBarHeightChanged` is `true`, and when the text view begins editing, if
`scrollsToLastItemOnKeyboardBeginsEditing` is `true`.

## How can I change the alignment of the message top and bottom labels?

The `messageTopLabel` and `messageBottomLabel` of a `MessageContentCell` span the whole width of the cell, not just
the width of the message bubble. Where their text appears is set by a `LabelAlignment`, which pairs an
`NSTextAlignment` with `textInsets` that are applied inside the label. By default incoming messages use `.left` with
a left inset of `42`, and outgoing messages use `.right` with a right inset of `42`.

To change the alignment for every message of one sender type, use the setters of `MessagesCollectionViewFlowLayout`,
which update all of its size calculators:

```Swift
if let layout = messagesCollectionView.collectionViewLayout as? MessagesCollectionViewFlowLayout {
  layout.setMessageIncomingMessageTopLabelAlignment(
    LabelAlignment(textAlignment: .left, textInsets: UIEdgeInsets(top: 0, left: 50, bottom: 0, right: 0)))
  layout.setMessageOutgoingMessageBottomLabelAlignment(
    LabelAlignment(textAlignment: .right, textInsets: UIEdgeInsets(top: 0, left: 0, bottom: 0, right: 16)))
}
```

There are matching setters for the cell top and bottom labels, such as `setMessageIncomingCellTopLabelAlignment(_:)`.

To choose the alignment per message, implement `messageTopLabelAlignment(for:at:in:)` or
`messageBottomLabelAlignment(for:at:in:)` of `MessagesLayoutDelegate`. Returning `nil` falls back to the alignment
set on the size calculator. Because the label spans the cell, lining its text up with an edge of the bubble means
computing insets from the bubble's frame. For example, this places the bottom label of incoming messages under the
right edge of the bubble:

```Swift
func messageBottomLabelAlignment(
  for message: MessageType,
  at indexPath: IndexPath,
  in messagesCollectionView: MessagesCollectionView)
  -> LabelAlignment?
{
  let layout = messagesCollectionView.messagesCollectionViewFlowLayout
  guard
    !isFromCurrentSender(message: message),
    let calculator = layout.cellSizeCalculatorForItem(at: indexPath) as? MessageSizeCalculator
  else { return nil }

  let bubbleMinX = calculator.avatarSize(for: message, at: indexPath).width
    + calculator.avatarLeadingTrailingPadding
    + calculator.messageContainerPadding(for: message).left
  let bubbleWidth = calculator.messageContainerSize(for: message, at: indexPath).width
  let trailingInset = max(layout.itemWidth - bubbleMinX - bubbleWidth, 0)

  return LabelAlignment(
    textAlignment: .right,
    textInsets: UIEdgeInsets(top: 0, left: bubbleMinX, bottom: 0, right: trailingInset))
}
```

This assumes the avatar sits at its default `.cellLeading` horizontal position for incoming messages. See
[#826](https://github.com/MessageKit/MessageKit/issues/826).

## How can I change the padding inside a text message bubble?

The space between the text and the edge of the bubble is set by the `incomingMessageLabelInsets` and
`outgoingMessageLabelInsets` of `TextMessageSizeCalculator`. By default they are
`UIEdgeInsets(top: 7, left: 18, bottom: 7, right: 14)` for incoming messages and
`UIEdgeInsets(top: 7, left: 14, bottom: 7, right: 18)` for outgoing messages, where the larger inset leaves room for
the tail of the bubble. The calculator adds them to the size of the text, so a larger inset makes the bubble taller
or wider, and passes them to `TextMessageCell`, which applies them to its `messageLabel`.

`MessagesCollectionViewFlowLayout` has a separate calculator for each text message kind, so set the insets on each
one you use, for example in `viewDidLoad()`:

```Swift
let layout = messagesCollectionView.messagesCollectionViewFlowLayout
let calculators = [
  layout.textMessageSizeCalculator,
  layout.attributedTextMessageSizeCalculator,
  layout.emojiMessageSizeCalculator,
]
for calculator in calculators {
  calculator.incomingMessageLabelInsets = UIEdgeInsets(top: 15, left: 18, bottom: 15, right: 14)
  calculator.outgoingMessageLabelInsets = UIEdgeInsets(top: 15, left: 14, bottom: 15, right: 18)
}
```

The `messageContainerPadding` set through `setMessageIncomingMessagePadding(_:)` and
`setMessageOutgoingMessagePadding(_:)` is different: it is the space around the outside of the bubble.

To use different insets for some messages only, return your own `TextMessageSizeCalculator` from
`textCellSizeCalculator(for:at:in:)` of `MessagesLayoutDelegate`, or from `attributedTextCellSizeCalculator(for:at:in:)`
or `emojiCellSizeCalculator(for:at:in:)`. Create it once and keep a reference to it, rather than creating one on
every call, and do not change the `itemSize` of the layout there, because the layout sizes each cell from the
calculator, not from `itemSize`:

```Swift
lazy var spaciousTextCalculator: TextMessageSizeCalculator = {
  let calculator = TextMessageSizeCalculator(layout: messagesCollectionView.messagesCollectionViewFlowLayout)
  calculator.incomingMessageLabelInsets = UIEdgeInsets(top: 15, left: 18, bottom: 15, right: 14)
  calculator.outgoingMessageLabelInsets = UIEdgeInsets(top: 15, left: 14, bottom: 15, right: 18)
  return calculator
}()

func textCellSizeCalculator(
  for message: MessageType,
  at _: IndexPath,
  in _: MessagesCollectionView)
  -> CellSizeCalculator?
{
  message.messageId.hasPrefix("announcement") ? spaciousTextCalculator : nil
}
```

Returning `nil` falls back to the calculator of the layout. See
[#1811](https://github.com/MessageKit/MessageKit/issues/1811).

## How can I add space between the keyboard and the input bar?

`MessagesViewController` keeps the input bar on top of the keyboard through the `keyboardManager` of
InputBarAccessoryView, so changing a constraint or the `padding` of the input bar yourself does not move it away
from the keyboard. Override `inputBarAdditionalBottomSpace()` instead. The keyboard manager calls it each time the
keyboard shows or changes its frame, and leaves the value it returns between the top of the keyboard and the bottom
of the input bar:

```Swift
final class ChatViewController: MessagesViewController {
  override func inputBarAdditionalBottomSpace() -> CGFloat {
    20
  }
}
```

The space only applies while the keyboard is shown. When it hides, the input bar goes back to the bottom of the
screen, so it has no gap in the closed state. The bottom inset of `messagesCollectionView` follows the input bar,
so the newest message stays visible above it.

While you drag the messages down to dismiss the keyboard, the input bar follows the keyboard without the space. Set
`shouldApplyAdditionBottomSpaceToInteractiveDismissal` of the `keyboardManager` to `true` to keep it during the drag:

```Swift
override func viewDidLoad() {
  super.viewDidLoad()
  keyboardManager.shouldApplyAdditionBottomSpaceToInteractiveDismissal = true
}
```

`additionalBottomInset` is different: it changes the bottom content inset of `messagesCollectionView` and does not
move the input bar. See [#1780](https://github.com/MessageKit/MessageKit/issues/1780).

## How can I show a link with a custom title?

Send the message as `.attributedText` and put the link on the title with the `.link` attribute. When `enabledDetectors(for:at:in:)`
of `MessagesDisplayDelegate` returns `.url`, `MessageLabel` treats every range that carries a `.link` attribute as a link, even when the
text of that range is not a URL:

```Swift
let text = NSMutableAttributedString(string: "Have a look at ")
text.append(NSAttributedString(string: "our docs", attributes: [.link: URL(string: "https://messagekit.github.io")!]))

let message = MockMessage(attributedText: text, user: sender, messageId: UUID().uuidString, date: Date())
```

```Swift
func enabledDetectors(for _: MessageType, at _: IndexPath, in _: MessagesCollectionView) -> [DetectorType] {
  [.url]
}
```

A tap on the title calls `didSelectURL(_:)` of `MessageCellDelegate` with the URL of the attribute, and the title gets the attributes
that `detectorAttributes(for:and:at:)` returns for `.url`, as a detected URL does. The attribute takes a `URL` or a `String` that
`URL(string:)` can read. See [#1776](https://github.com/MessageKit/MessageKit/issues/1776).

## How can I respond only to taps on the text of the message top label?

`MessageContentCell` calls `didTapMessageTopLabel(in:)` of `MessageCellDelegate` for a tap anywhere in the frame of
`messageTopLabel`, and that frame spans the whole width of the cell, so a tap on the empty space beside a short date
or name calls it too. The same goes for `messageBottomLabel`, `cellTopLabel` and `cellBottomLabel`.

The tap reaches the cell through `messageTapGestureRecognizer` of `MessagesCollectionView`, so inside the delegate
method you can ask that recognizer where the tap landed and ignore it when it misses the text. The label draws its
text inside its bounds inset by `textInsets`, lined up by `textAlignment` and centered vertically:

```Swift
extension InsetLabel {
  /// The frame of the text the label draws, in its own coordinate space.
  var drawnTextFrame: CGRect {
    let availableRect = bounds.inset(by: textInsets)
    let textSize = textRect(forBounds: availableRect, limitedToNumberOfLines: numberOfLines).size
    let isRightToLeft = effectiveUserInterfaceLayoutDirection == .rightToLeft

    let x: CGFloat
    switch textAlignment {
    case .center:
      x = availableRect.midX - textSize.width / 2
    case .right:
      x = availableRect.maxX - textSize.width
    case .natural where isRightToLeft, .justified where isRightToLeft:
      x = availableRect.maxX - textSize.width
    default:
      x = availableRect.minX
    }
    let y = availableRect.midY - textSize.height / 2
    return CGRect(origin: CGPoint(x: x, y: y), size: textSize)
  }
}
```

```Swift
func didTapMessageTopLabel(in cell: MessageCollectionViewCell) {
  guard
    let cell = cell as? MessageContentCell,
    let tapLocation = messagesCollectionView.messageTapGestureRecognizer?.location(in: cell.messageTopLabel),
    cell.messageTopLabel.drawnTextFrame.contains(tapLocation),
    let indexPath = messagesCollectionView.indexPath(for: cell)
  else { return }

  let message = messageForItem(at: indexPath, in: messagesCollectionView)
  // Respond to the tap on the text, for example push a view controller for `message`
}
```

A tap beside the text then does nothing. It does not fall through to `didTapBackground(in:)`, because the cell has
already picked `didTapMessageTopLabel(in:)` by the time the delegate method runs. Pad the frame with
`drawnTextFrame.insetBy(dx: -8, dy: -8)` if the text is small and hard to hit. See
[#1888](https://github.com/MessageKit/MessageKit/issues/1888).
