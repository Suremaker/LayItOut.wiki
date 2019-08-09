* IComponent
  * [Component](#component)
  * [Image](#image)
  * [Label](#label)
  * [Link](#link)

* IWrappingComponent
  * [Panel](#panel)
  * [Viewport](#viewport)

* IContainer
  * [HBox](#hbox)
  * [Stack](#stack)
  * [TextBox](#textbox)
  * [VBox](#vbox)

## IComponent

Basic interface describing any component.


### Component

Implements: `IComponent`

A generic component that can have dimensions and specified alignment.

**Sample usage:**

It is a base class for all components. It allows specifying dimensions like `Width` and `Height` as well as `Alignment` that is used when rendering space is bigger than component dimensions.

The `Width` and `Height` controls the component dimensions on the layout.

They can be **absolute values**, where component will take the specified size regardless of it's content:
```xml
<Form>
  <HBox Width="400" Height="100">
    <Label Text="Hi Bob! How are you my friend?" Width="60" Height="30" Font="Calibri;15"/>
    <Panel Width="40" Height="40" BackgroundColor="red"><Label Text="X" Font="Calibri;15"/></Panel>
    <Panel Width="30" Height="30" BackgroundColor="blue"><Label Text="Y" Font="Calibri;15"/></Panel>
  </HBox>
</Form>
```
![Component_snippet_1.png](assets/Component_snippet_1.png)


They can be not specified or just **-**, so component will take the minimum required size to render it's content:
```xml
<Form>
  <HBox>
    <Label Text="Hi Bob! How are you my friend?" Width="-" Height="-" Font="Calibri;15"/>
    <Panel BackgroundColor="red"><Label Text="X" Font="Calibri;15"/></Panel>
    <Panel BackgroundColor="blue"><Label Text="Y" Font="Calibri;15"/></Panel>
  </HBox>
</Form>
```
![Component_snippet_2.png](assets/Component_snippet_2.png)


They can be mixed as well:
```xml
<Form>
  <HBox Width="400">
    <Label Text="Hi Bob! How are you my friend?" Width="60" Height="-" Font="Calibri;15"/>
    <Panel BackgroundColor="red" Height="40"><Label Text="X" Font="Calibri;15"/></Panel>
    <Panel BackgroundColor="blue" Width="60"><Label Text="Y" Font="Calibri;15"/></Panel>
  </HBox>
</Form>
```
![Component_snippet_3.png](assets/Component_snippet_3.png)


Finally, they can be ** * **, so component would take remaining available space:
```xml
<Form>
  <HBox Width="400">
    <Label Text="Hi Bob! How are you my friend?" Width="60" Font="Calibri;15"/>
    <Panel BackgroundColor="red" Width="*" Height="*"><Label Text="X" Font="Calibri;15"/></Panel>
    <Panel BackgroundColor="blue"><Label Text="Y" Font="Calibri;15"/></Panel>
  </HBox>
</Form>
```
![Component_snippet_4.png](assets/Component_snippet_4.png)


The `Alignment` property controls how the component should be placed within the container if it's size is smaller than available place.
By default it will be aligned top-left, but it can be changed:

```xml
<Form>
  <HBox Width="400">
    <Label Text="Hi Bob! How are you my friend?" Width="60" Font="Calibri;15"/>
    <Panel BackgroundColor="red" Width="*" Height="40" Alignment="center">
      <Label Text="X" Alignment="bottom center" Font="Calibri;15"/>
    </Panel>
    <Panel BackgroundColor="blue" Alignment="bottom left" Width="50" Height="40">
      <Label Text="Y" Alignment="top right" Font="Calibri;15"/>
    </Panel>
  </HBox>
</Form>
```
![Component_snippet_5.png](assets/Component_snippet_5.png)


```xml
<Form>
  <VBox Width="60">
    <Panel BackgroundColor="red" Width="40" Height="40" Alignment="top left" />
    <Panel BackgroundColor="green" Width="40" Height="40" Alignment="top center" />
    <Panel BackgroundColor="blue" Width="40" Height="40" Alignment="top right" />
  </VBox>
</Form>
```
![Component_snippet_6.png](assets/Component_snippet_6.png)


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Image

Implements: `IComponent`

An image component allowing to include images in the layout.

When loaded via `FormLoader`, the images are resolved via `AssetLoader` instance.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Scaling|[ImageScaling](Types#imagescaling)|`Fill`|Specifies if and how image is scaled to the actual size of the component.|
|Src|[AssetSource](Types#assetsource)|`-none-`|Image source. When parsed from XML, it can be a string containing image name or inline image base64 encoded in with prefix `base64:`.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Label

Implements: `IComponent`

A label component allowing to include text in the layout.

**Sample usage:**

The simple label allows to display text as follows:

```xml
<Form>
  <Label Text="Hello world!" Font="Calibri;20" TextColor="black"/>
</Form>
```
![Label_snippet_1.png](assets/Label_snippet_1.png)


The `Inline` attribute controls if text can break at the end of line or enforce rendering in one line.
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

The `LineHeight` allow to control height of the line, where `1.0` is default font height.
```xml
<Form>
  <VBox Width="300">
    <Label LineHeight="1.2" Font="Calibri;20" TextColor="green" Text="Hello friend, what's a beautiful day today, don't you agree?" />
	<Label LineHeight="0.8" Font="Calibri;20" TextColor="blue" Text="Hello friend, what's a beautiful day today, don't you agree?" />
  </VBox>
</Form>
```
![Label_snippet_3.png](assets/Label_snippet_3.png)


The `TextContinuation` is useful if label is being used within a `TextBox` component. It allows controlling if given label is a continuation of the previous one or a space should be inserted in between.

```xml
<Form>
  <TextBox>
    <Label Text="H" Font="Calibri;20" TextColor="green" />
	<Label Text="E" TextContinuation="true" Font="Calibri;20" TextColor="black"/>
	<Label Text="L" TextContinuation="true" Font="Calibri;20" TextColor="red"/>
	<Label Text="L" TextContinuation="true" Font="Calibri;20" TextColor="blue"/>
	<Label Text="O" TextContinuation="true" Font="Calibri;20" TextColor="brown"/>
	<Label Text="friend" TextContinuation="false" Font="Calibri;20" TextColor="black"/>
	<Label Text="!" TextContinuation="true" Font="Calibri;20" TextColor="red"/>
  </TextBox>
</Form>
```
![Label_snippet_4.png](assets/Label_snippet_4.png)


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Font|[FontInfo](Types#fontinfo)|`<none>`|Font details.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Inline|System.Boolean|`False`|Specifies if whole text should render in-line or can break line between words.|
|LineHeight|System.Single|`1`|Line height multiplier, where 1.0 is a default size.|
|Text|System.String|`null`|Text to render.|
|TextAlignment|[TextAlignment](Types#textalignment)|`Left`|Text alignment within component dimensions.|
|TextColor|System.Drawing.Color|`Color [Black]`|Color used to render text.|
|TextContinuation|System.Boolean|`False`|Specifies if that block of text should be rendered immediately after the last one.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Link

Implements: `IComponent`

A link component allowing to include text in the layout with **Uri** metadata.

**Sample usage:**

The link is a label that allows specifying `Uri` of the link, that would be included and possible to follow when form is rendered as PDF:

```xml
<Form>
  <TextBox>
    <Label Text="Hey, you have to visit this" Font="Calibri;20" TextColor="black"/>
    <Link Text="website" Font="Calibri;20" TextColor="blue" Uri="http://google.com"/>
  </TextBox>
</Form>
```
![Link_snippet_1.png](assets/Link_snippet_1.png)



|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Font|[FontInfo](Types#fontinfo)|`<none>`|Font details.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Inline|System.Boolean|`False`|Specifies if whole text should render in-line or can break line between words.|
|LineHeight|System.Single|`1`|Line height multiplier, where 1.0 is a default size.|
|Text|System.String|`null`|Text to render.|
|TextAlignment|[TextAlignment](Types#textalignment)|`Left`|Text alignment within component dimensions.|
|TextColor|System.Drawing.Color|`Color [Black]`|Color used to render text.|
|TextContinuation|System.Boolean|`False`|Specifies if that block of text should be rendered immediately after the last one.|
|Uri|System.String|`null`|Link reference.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

## IWrappingComponent

Interface describing a component containing child component.


### Panel

Implements: `IWrappingComponent`

A panel component that can have margin, border, padding, background color and hold inner component.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|BackgroundColor|System.Drawing.Color|`Color [Empty]`|Panel background color that would be rendered over padding and inner component area, before rendering the inner component.|
|Border|[Border](Types#border)|`0 Color [Empty]`|Border that is defined between panel's margin and padding areas. The border values are included in component overall dimensions (**Width**/**Height**).|
|BorderRadius|[BorderRadius](Types#borderradius)|`0 0 0 0`|Border radius that can be specified if the border should be rounded.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Margin|[Spacer](Types#spacer)|`- - - -`|Margin that is defined around the panel borders. The margin values are included in component overall dimensions (**Width**/**Height**). If background color is specified, it is **not rendered** over the margin area.|
|Padding|[Spacer](Types#spacer)|`- - - -`|Padding that is defined between the border and inner component. The padding values are included in component overall dimensions (**Width**/**Height**). If background color is specified, it is rendered over the padding area.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Viewport

Implements: `IWrappingComponent`

A generic component that can have dimensions and specified alignment.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|ClipMargin|[Spacer](Types#spacer)|`- - - -`|Allows to clip the inner component from left,right,top and bottom directions|
|ContentAlignment|[Alignment](Types#alignment)|`Top Left`|Specifies how inner component should be aligned within the view|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Inner|[IComponent](Types#icomponent)|`null`||
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

## IContainer

Interface describing components containing a list of child-components.


### HBox

Implements: `IContainer`

A container that will lay-out it's children horizontally, one next to the other.

When measured, it will take a size to fit all it's children.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|ContentAlignment|[HorizontalAlignment](Types#horizontalalignment)|`Left`|Specifies how the block of child components should be aligned horizontally if together their total width is smaller than container width.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Stack

Implements: `IContainer`

A container that will lay-out it's children one on top of the other, where the last one would be on top.

When measured, it will take a size to fit all it's children.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### TextBox

Implements: `IContainer`

Text box container allowing to lay-out text composed of various size/font/color text and link blocks.

The container can hold multiple instances of **Label** or **Link** components.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|TextAlignment|[TextAlignment](Types#textalignment)|`Left`|Text alignment used to align all the rendered text. Please note that *TextAlignment* property of child components will be **ignored**.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### VBox

Implements: `IContainer`

A container that will lay-out it's children vertically, one above the other.

When measured, it will take a size to fit all it's children.


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|ContentAlignment|[VerticalAlignment](Types#verticalalignment)|`Top`|Specifies how the block of child components should be aligned vertically if their total height is smaller than container height.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

