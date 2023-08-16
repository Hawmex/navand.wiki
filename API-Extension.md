Navand's API is extensible in many aspects. For example, you can easily create
your own widgets that paint specific HTML elements. In this case, Navand provides
classes like `PaintedWidget`, `ChildlessPaintedNode`, `SingleChildPaintedNode`,
`MultiChildPaintedNode`, etc. that you can extend to create your own widgets and
nodes.

# Examples

## Custom Heading

Let's create an `H1` widget that paints an `<h1 />` element on the screen.

First, we extend the `PaintedWidget` class and define our constructor. We can
inherit properties such as `style` and `animation` from the parent class. Then,
we return a custom node in `H1.createNode` and define it later.

To define our node, we extend the `ChildlessPaintedNode` class and pass
`html.HeadingElement.h1()` to its constructor. Then, in `assembleElement` we
assign the widget's value to the element's text.

```dart
final class H1 extends PaintedWidget {
  final String value;

  const H1(
    this.value, {
    super.style,
    super.animation,
    super.onTap,
    super.onPointerDown,
    super.onPointerUp,
    super.onPointerEnter,
    super.onPointerLeave,
    super.onPointerMove,
    super.onPointerCancel,
    super.onPointerOver,
    super.onPointerOut,
    super.key,
    super.ref,
  });

  // Create a corresponding node.
  @override
  H1Node createNode() => H1Node(this);
}

final class H1Node extends ChildlessPaintedNode<Text, html.HeadingElement> {
  // Pass `html.HeadingElement.h1()` as its element.
  H1Node(super.widget) : super(element: html.HeadingElement.h1());

  @override
  void assembleElement() {
    super.assembleElement();

    // Set the text of the element to the widget's value.
    element.text = widget.value;
  }
}
```