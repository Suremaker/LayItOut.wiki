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

#### Component Width and Height

The `Width` and `Height` controls the component dimensions on the layout.

They can be **absolute values**, where component will take the specified size regardless of it's content:
```xml
<Form>
  <Panel Width="200" Height="200" BackgroundColor="red">
    <Panel Width="100" Height="150" BackgroundColor="green">
      <Label Width="60" Height="100" Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_1.png](assets/Component_snippet_1.png)


They can be not specified or just `-`, so component will take the minimum required size to render it's content:
```xml
<Form>
  <Panel Width="-" Height="-" BackgroundColor="red">
    <Panel BackgroundColor="green">
      <Label Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_2.png](assets/Component_snippet_2.png)


*In this case the red panel is not visible as it's entire content is taken by child panel.*

They can be mixed as well:
```xml
<Form>
  <Panel Width="-" Height="200" BackgroundColor="red">
    <Panel Width="80" BackgroundColor="green">
      <Label Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_3.png](assets/Component_snippet_3.png)


Finally, they can be `*`, so component would take remaining available space:
```xml
<Form>
  <Panel Width="400" Height="100" BackgroundColor="red">
    <Panel BackgroundColor="green" Width="*">
      <Label Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_4.png](assets/Component_snippet_4.png)


#### Component Alignment

The `Alignment` property controls how the component should be placed within the container if it's size is smaller than available place.
By default it will be aligned top-left, but it can be changed:

```xml
<Form>
  <Panel Width="300" Height="200">
    <Panel Width="200" Height="150" Alignment="bottom right" BackgroundColor="red">
      <Panel Width="100" Height="130" Alignment="center left" BackgroundColor="green">
        <Label Width="60" Height="80" Alignment="bottom center" Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
      </Panel>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_5.png](assets/Component_snippet_5.png)


#### When component is too big

It may happen that component dimensions are bigger than the container space. In such situation the content will be clipped as the library will try to not allow content overlaying outside of allowed dimensions.

```xml
<Form>
  <Panel Width="80" Height="120" BackgroundColor="red">
    <Panel Width="100" Height="100" Alignment="center left" BackgroundColor="green">
      <Label Width="100" Height="60" Text="Hi Bob! How are you my friend?" Font="Calibri;15" TextColor="white"/>
    </Panel>
  </Panel>
</Form>
```
![Component_snippet_6.png](assets/Component_snippet_6.png)


#### Other cases

While the `Component` itself is generally useless except the scenario where it is needed to introduce spaces between other components - please [HBox](#hbox) and [VBox](#vbox) containers for details.
### Component members


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### Image

Implements: `IComponent`

An image component allowing to include images in the layout.

When loaded via `FormLoader`, the images are resolved via `AssetLoader` instance.

**Sample usage:**

The simple allows to embed the image using it's original size:

```xml
<Form>
  <Image Src="image.png" />
</Form>
```
![Image_snippet_1.png](assets/Image_snippet_1.png)


When `Width` or `Height` is specified, the image will be scaled (enlarged or shrunk) to fit to the specified dimensions:

```xml
<Form>
  <Image Src="image.png" Width="40" Height="40" />
</Form>
```
![Image_snippet_2.png](assets/Image_snippet_2.png)


The `Scaling` attribute controls the scaling behaviour, allowing to decide if the image has to be:
* scaled to fit the content (`Fill` value, which is default),
* scaled with preserving aspect ratio (`Uniform`),
* left as is (`None` option), which would lead to image being clipped from the bottom-right corner if get's too big.

```xml
<Form>
  <VBox>
    <Image Src="image.png" Scaling="Fill" Width="300" Height="300" />
    <Image Src="image.png" Scaling="Uniform" Width="300" Height="300" />
    <Image Src="image.png" Scaling="None" Width="300" Height="300" />
  </VBox>
</Form>
```
![Image_snippet_3.png](assets/Image_snippet_3.png)


In order to clip image from other sides, please use [Viewport](#viewport).


### Image members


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
    <Label LineHeight="1.2" Font="Calibri;20" TextColor="green"
      Text="Hello friend, what's a beautiful day today, don't you agree?" />
    <Label LineHeight="0.8" Font="Calibri;20" TextColor="blue"
      Text="Hello friend, what's a beautiful day today, don't you agree?" />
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

### Label members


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


### Link members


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

**Sample usage:**

The panel can be used in many different scenarios. 

It allows to specify a **background color** for an inner component:
```xml
<Form>
  <Panel BackgroundColor="green">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_1.png](assets/Panel_snippet_1.png)


It allows to add **padding** around inner component as well, where padded space will contain the specified background color:
```xml
<Form>
  <Panel BackgroundColor="green" Padding="5">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_2.png](assets/Panel_snippet_2.png)


As an alternative it is possible to use **margin**, if whole component should be rendered with a space (without the background color):
```xml
<Form>
  <Panel BackgroundColor="green" Margin="5">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_3.png](assets/Panel_snippet_3.png)


The panel allows as well to draw a **border** around the component, which is located between the padding and margin areas:
```xml
<Form>
  <Panel BackgroundColor="green" Margin="5" Padding="5" Border="2 red">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_4.png](assets/Panel_snippet_4.png)


The border can be **rounded** as well - it is a matter of specifying border radius:
```xml
<Form>
  <Panel BackgroundColor="green" Margin="5" Padding="5" Border="2 red" BorderRadius="10">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_5.png](assets/Panel_snippet_5.png)


It is possible to use different values for different sides of the panel:
* Margin, Padding accepts also `[vertical] [horizontal]` or `[top] [left] [bottom] [right]`,
* BorderRadius accepts also `[top] [bottom]` or `[top left] [top right] [bottom right] [bottom left]`

```xml
<Form>
  <Panel BackgroundColor="green" Margin="10 5 15 20" Padding="3 10 3 10" Border="2 red" BorderRadius="0 10 10 5">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_6.png](assets/Panel_snippet_6.png)


It is possible to use `*` for Margin and Padding, allowing to take remaining space (it would also work for the child Width/Height dimensions):

```xml
<Form>
  <Panel Width="200" Height="100" BackgroundColor="green" Margin="*" Padding="10 5 10 *" Border="2 red" BorderRadius="5">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_7.png](assets/Panel_snippet_7.png)


Please note here, that horizontal space has been distributed evenly between three parts, left margin, right padding and right margin.  
Also it's worth to note that panel Width/Height has to be bigger than necessary (either absolute or `*`) as `*` works on the excessive spaces.

Finally, if panel dimensions are smaller than the sum of margin, border, padding and inner component size, then panel parts will get clipped starting from inner-element then going outwards up to the margin:
```xml
<Form>
  <Panel Width="100" Height="100" BackgroundColor="green" Margin="20" Padding="20" Border="1 red">
    <Label Text="Hello world!" Font="Calibri;15" TextColor="white"/>
  </Panel>
</Form>
```
![Panel_snippet_8.png](assets/Panel_snippet_8.png)

### Panel members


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

Allows rendering a part of a bigger component in the smaller container.

**Sample usage:**

The use case is to display only a part of the bigger component, allowing to clip it from any side.

```xml
<Form>
  <VBox>
    <Viewport Width="300" Height="300" ContentAlignment="top left">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
    <Viewport Width="300" Height="300" ContentAlignment="bottom right">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
    <Viewport Width="300" Height="300" ContentAlignment="center">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
  </VBox>
</Form>
```
![Viewport_snippet_1.png](assets/Viewport_snippet_1.png)


It also allows to specify clip margins:

```xml
<Form>
  <VBox>
    <Viewport Width="300" Height="300" ContentAlignment="bottom right" ClipMargin="0">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
    <Viewport Width="300" Height="300" ContentAlignment="bottom right" ClipMargin="50">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
    <Viewport Width="300" Height="300" ContentAlignment="bottom right" ClipMargin="0 0 150 50">
      <Image Src="image.png" Width="600" Scaling="Uniform" />
    </Viewport>
  </VBox>
</Form>
```
![Viewport_snippet_2.png](assets/Viewport_snippet_2.png)


### Viewport members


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

**Sample usage:**

### Basic HBox usage

HBox lays out the inner components horizontally from left to right:

```xml
<Form>
  <HBox>
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </HBox>
</Form>
```
![HBox_snippet_1.png](assets/HBox_snippet_1.png)


By default, the HBox will try to expand to accommodate it's all components. If it's smaller than required size, it will clip the components from the bottom-right:
```xml
<Form>
  <HBox Width="85" Height="35">
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </HBox>
</Form>
```
![HBox_snippet_2.png](assets/HBox_snippet_2.png)


If it is bigger than required size, it will lay the components as is:
```xml
<Form>
  <HBox Width="200" Height="80">
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </HBox>
</Form>
```
![HBox_snippet_3.png](assets/HBox_snippet_3.png)


The `ContentAlignment` allows to control horizontal alignment of the components, allowing to align them right as well:
```xml
<Form>
  <HBox Width="200" Height="80" ContentAlignment="right" >
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </HBox>
</Form>
```
![HBox_snippet_4.png](assets/HBox_snippet_4.png)


It honors components with `unlimited size`, distributing it evenly between all of them:
```xml
<Form>
  <HBox Width="200" Height="80">
    <Panel Width="*" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="*" Height="40" BackgroundColor="blue" />
  </HBox>
</Form>
```
![HBox_snippet_5.png](assets/HBox_snippet_5.png)


### Advanced HBox usage

The distribution of components with `unlimited` size works the way that first the desired component size is obtained and only then any remaining space is distributed evenly between all participating components.
In the sample below, each label has different width, but all of them are expanded by the same space:

```xml
<Form>
  <HBox Width="400">
    <Panel Width="*" BackgroundColor="red">
      <Label Text="Hello" Font="Calibri;20" TextColor="white" />
    </Panel>
    <Panel Width="*" BackgroundColor="green">
      <Label Text="How are you?" Font="Calibri;20" TextColor="white" />
    </Panel>
    <Panel Width="*" BackgroundColor="blue">
      <Label Text="Have a nice day!" Font="Calibri;20" TextColor="white" />
    </Panel>
  </HBox>
</Form>
```
![HBox_snippet_6.png](assets/HBox_snippet_6.png)

### HBox members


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

**Sample usage:**

This is a sample usage of stack:

```xml
<Form>
  <Stack>
    <Image Src="image.png" />
    <Image Src="image.png" Width="120" Scaling="Uniform" Alignment="top left" />
    <Image Src="image.png" Width="120" Scaling="Uniform" Alignment="top right" />
    <Image Src="image.png" Width="120" Scaling="Uniform" Alignment="bottom left" />
    <Image Src="image.png" Width="120" Scaling="Uniform" Alignment="bottom right" />
    <Label Font="Calibri;100" TextColor="red" Text="Hi!" Alignment="center" />
  </Stack>
</Form>
```
![Stack_snippet_1.png](assets/Stack_snippet_1.png)

### Stack members


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

### TextBox

Implements: `IContainer`

Text box container allowing to lay-out text composed of various size/font/color text and link blocks.

The container can hold multiple instances of **Label** or **Link** components.

**Sample usage:**

The following example presents how to combine text having multiple colors, fonts and contains links, while `TextAlignment` allows to control how to layout the text within the line:

```xml
<Form>
  <VBox>
    <TextBox Width="250">
      <Label Font="Calibri;30;bold" TextColor="green" Text="Hello!&#10;" />
      <Label Font="Calibri;20" TextColor="black" Text="Hello my dear"/>
      <Label Font="Calibri;20;bold" TextColor="green" Text="friend"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="." />
      <Label Font="Calibri;20" TextColor="black"
        Text="It's a long time since we spoke. Did you see my new" />
      <Link Font="Calibri;20" TextColor="blue" Text="project"
        Uri="https://github.com/Suremaker/LayItOut"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="?" />
    </TextBox>
    <TextBox Width="250" TextAlignment="right" >
      <Label Font="Calibri;30;bold" TextColor="green" Text="Hello!&#10;" />
      <Label Font="Calibri;20" TextColor="black" Text="Hello my dear"/>
      <Label Font="Calibri;20;bold" TextColor="green" Text="friend"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="." />
      <Label Font="Calibri;20" TextColor="black"
        Text="It's a long time since we spoke. Did you see my new" />
      <Link Font="Calibri;20" TextColor="blue" Text="project"
        Uri="https://github.com/Suremaker/LayItOut"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="?" />
    </TextBox>
    <TextBox Width="250" TextAlignment="justify" >
      <Label Font="Calibri;30;bold" TextColor="green" Text="Hello!&#10;" />
      <Label Font="Calibri;20" TextColor="black" Text="Hello my dear"/>
      <Label Font="Calibri;20;bold" TextColor="green" Text="friend"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="." />
      <Label Font="Calibri;20" TextColor="black"
        Text="It's a long time since we spoke. Did you see my new" />
      <Link Font="Calibri;20" TextColor="blue" Text="project"
        Uri="https://github.com/Suremaker/LayItOut"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="?" />
    </TextBox>
    <TextBox Width="250" TextAlignment="center" >
      <Label Font="Calibri;30;bold" TextColor="green" Text="Hello!&#10;" />
      <Label Font="Calibri;20" TextColor="black" Text="Hello my dear"/>
      <Label Font="Calibri;20;bold" TextColor="green" Text="friend"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="." />
      <Label Font="Calibri;20" TextColor="black"
        Text="It's a long time since we spoke. Did you see my new" />
      <Link Font="Calibri;20" TextColor="blue" Text="project"
        Uri="https://github.com/Suremaker/LayItOut"/>
      <Label Font="Calibri;20" TextColor="black" TextContinuation="true" Text="?" />
    </TextBox>
  </VBox>
</Form>
```
![TextBox_snippet_1.png](assets/TextBox_snippet_1.png)

### TextBox members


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

**Sample usage:**

### Basic VBox usage

VBox lays out the inner components vertically from top to bottom:

```xml
<Form>
  <VBox>
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </VBox>
</Form>
```
![VBox_snippet_1.png](assets/VBox_snippet_1.png)


By default, the VBox will try to expand to accommodate it's all components. If it's smaller than required size, it will clip the components from the bottom-right:
```xml
<Form>
  <VBox Width="35" Height="85">
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </VBox>
</Form>
```
![VBox_snippet_2.png](assets/VBox_snippet_2.png)


If it is bigger than required size, it will lay the components as is:
```xml
<Form>
  <VBox Width="80" Height="200">
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </VBox>
</Form>
```
![VBox_snippet_3.png](assets/VBox_snippet_3.png)


The `ContentAlignment` allows to control vertical alignment of the components, allowing to align them bottom as well:
```xml
<Form>
  <VBox Width="80" Height="200" ContentAlignment="bottom" >
    <Panel Width="50" Height="50" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="40" BackgroundColor="blue" />
  </VBox>
</Form>
```
![VBox_snippet_4.png](assets/VBox_snippet_4.png)


It honors components with `unlimited size`, distributing it evenly between all of them:
```xml
<Form>
  <VBox Height="200">
    <Panel Width="50" Height="*" BackgroundColor="red" />
    <Panel Width="30" Height="30" BackgroundColor="green" />
    <Panel Width="40" Height="*" BackgroundColor="blue" />
  </VBox>
</Form>
```
![VBox_snippet_5.png](assets/VBox_snippet_5.png)


### Advanced VBox usage

The distribution of components with `unlimited` size works the way that first the desired component size is obtained and only then any remaining space is distributed evenly between all participating components.
In the sample below, each label has different height, but all of them are expanded by the same space:

```xml
<Form>
  <VBox Width="80" Height="300">
    <Panel Width="*" Height="*" BackgroundColor="red">
      <Label Text="Hello" Font="Calibri;20" TextColor="white" />
    </Panel>
    <Panel Width="*" Height="*" BackgroundColor="green">
      <Label Text="How are you?" Font="Calibri;20" TextColor="white" />
    </Panel>
    <Panel Width="*" Height="*" BackgroundColor="blue">
      <Label Text="Have a nice day, won't you agree?" Font="Calibri;20" TextColor="white" />
    </Panel>
  </VBox>
</Form>
```
![VBox_snippet_6.png](assets/VBox_snippet_6.png)

### VBox members


|Member|Type|Default value|Description|
|--|--|--|--|
|Alignment|[Alignment](Types#alignment)|`Top Left`|Component alignment. Used when component is given more space to lay-out than it's actual dimensions.|
|ContentAlignment|[VerticalAlignment](Types#verticalalignment)|`Top`|Specifies how the block of child components should be aligned vertically if their total height is smaller than container height.|
|Height|[SizeUnit](Types#sizeunit)|`-`|Component height. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|
|Width|[SizeUnit](Types#sizeunit)|`-`|Component width. If **not set**, the minimum measure size will be used. If set to **unlimited**, component will expand to take all free space. It can be set to **absolute** size as well.|

