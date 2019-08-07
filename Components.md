
* [Component](#component)
* [HBox](#hbox)
* [Image](#image)
* [Label](#label)
* [Link](#link)
* [Panel](#panel)
* [Stack](#stack)
* [TextBox](#textbox)
* [VBox](#vbox)
* [Viewport](#viewport)

## Component

A generic component that can have dimensions and specified alignment.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## HBox

A container that will lay-out it's children horizontally, one next to the other.

When measured, it will take a size to fit all it's children.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|ContentAlignment|[LayItOut.Attributes.HorizontalAlignment](Types#horizontalalignment)|Specifies how the block of child components should be aligned horizontally if together their total width is smaller than container width.|`Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Image

An image component allowing to include images in the layout.

When loaded via `FormLoader`, the images are resolved via `AssetLoader` instance.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Scaling|[LayItOut.Attributes.ImageScaling](Types#imagescaling)|Specifies if and how image is scaled to the actual size of the component.|`Fill`|
|Src|[LayItOut.Attributes.AssetSource](Types#assetsource)|Image source. When parsed from XML, it can be a string containing image name or inline image base64 encoded in with prefix `base64:`.|`-none-`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Label

A label component allowing to include text in the layout.

**Sample usage:**

The simple label allows to display text as follows:

```xml
<Form>
	<Label Text="Hello world!" Font="Calibri;20" TextColor="black"/>
</Form>
```
![Label_snippet_1.png](assets/Label_snippet_1.png)


The `Inline` attribute controls if text can break (**default option**) at the end of line or enforce rendering in one line. 
```xml
<Form>
	<HBox>
		<Label Text="Hello world!" Width="65" Font="Calibri;20" TextColor="black" />
		<Label Text="Hello world!" Inline="true" Width="65" Font="Calibri;20" TextColor="black" />
	</HBox>
</Form>
```
![Label_snippet_2.png](assets/Label_snippet_2.png)


Please note that text will get clipped when get outside of label boundary.

|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Font|[LayItOut.Attributes.FontInfo](Types#fontinfo)|Font details.|`<none>`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Inline|System.Boolean|Specifies if whole text should render in-line or can break line between words.|`False`|
|LineHeight|System.Single|Line height multiplier.|`1`|
|Text|System.String|Text to render.|`null`|
|TextAlignment|[LayItOut.Attributes.TextAlignment](Types#textalignment)|Text alignment within component dimensions.|`Left`|
|TextColor|System.Drawing.Color|Color used to render text.|`Color [Black]`|
|TextContinuation|System.Boolean|Specifies if that block of text should be rendered immediately after the last one.|`False`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Link

A link component allowing to include text in the layout with **Href** metadata.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Font|[LayItOut.Attributes.FontInfo](Types#fontinfo)|Font details.|`<none>`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Href|System.String|Link reference.|`null`|
|Inline|System.Boolean|Specifies if whole text should render in-line or can break line between words.|`False`|
|LineHeight|System.Single|Line height multiplier.|`1`|
|Text|System.String|Text to render.|`null`|
|TextAlignment|[LayItOut.Attributes.TextAlignment](Types#textalignment)|Text alignment within component dimensions.|`Left`|
|TextColor|System.Drawing.Color|Color used to render text.|`Color [Black]`|
|TextContinuation|System.Boolean|Specifies if that block of text should be rendered immediately after the last one.|`False`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Panel

A panel component that can have margin, border, padding, background color and hold inner component.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|BackgroundColor|System.Drawing.Color|Panel background color that would be rendered over padding and inner component area, before rendering the inner component.|`Color [Empty]`|
|Border|[LayItOut.Attributes.Border](Types#border)|Border that is defined between panel's margin and padding areas. The border values are included in component overall dimensions (**Width**/**Height**).|`0 Color [Empty]`|
|BorderRadius|[LayItOut.Attributes.BorderRadius](Types#borderradius)|Border radius that can be specified if the border should be rounded.|`0 0 0 0`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Margin|[LayItOut.Attributes.Spacer](Types#spacer)|Margin that is defined around the panel borders. The margin values are included in component overall dimensions (**Width**/**Height**). If background color is specified, it is **not rendered** over the margin area.|`- - - -`|
|Padding|[LayItOut.Attributes.Spacer](Types#spacer)|Padding that is defined between the border and inner component. The padding values are included in component overall dimensions (**Width**/**Height**). If background color is specified, it is rendered over the padding area.|`- - - -`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Stack

A container that will lay-out it's children one on top of the other, where the last one would be on top.

When measured, it will take a size to fit all it's children.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## TextBox

Text box container allowing to lay-out text composed of various size/font/color text and link blocks.

The container can hold multiple instances of **Label** or **Link** components.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|TextAlignment|[LayItOut.Attributes.TextAlignment](Types#textalignment)|Text alignment used to align all the rendered text. Please note that *TextAlignment* property of child components will be **ignored**.|`Left`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## VBox

A container that will lay-out it's children vertically, one above the other.

When measured, it will take a size to fit all it's children.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|ContentAlignment|[LayItOut.Attributes.VerticalAlignment](Types#verticalalignment)|Specifies how the block of child components should be aligned vertically if their total height is smaller than container height.|`Top`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

## Viewport

A generic component that can have dimensions and specified alignment.


|Member|Type|Description|Default value|
|--|--|--|--|
|Alignment|[LayItOut.Attributes.Alignment](Types#alignment)|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|`Top Left`|
|ClipMargin|[LayItOut.Attributes.Spacer](Types#spacer)|Allows to clip the inner component from left,right,top and bottom directions|`- - - -`|
|ContentAlignment|[LayItOut.Attributes.Alignment](Types#alignment)|Specifies how inner component should be aligned within the view|`Top Left`|
|Height|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|
|Inner|[LayItOut.Components.IComponent](Types#icomponent)||`null`|
|Width|[LayItOut.Attributes.SizeUnit](Types#sizeunit)|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|`-`|

