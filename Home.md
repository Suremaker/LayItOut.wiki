## LayItOut wiki page

### Loading forms

Required package: [LayItOut](https://www.nuget.org/packages/LayItOut)

Sample form.xml:

```xml
<Form>
  <Panel Margin="1" Padding="10" Border="1 black" BackgroundColor="#f0f0ff">
    <Label Text="Hello world!" Font="Arial;15"/>
  </Panel>
</Form>
```

Loading form:

```c#
var loader = new FormLoader();

Form form;
using (var stream = File.OpenRead("form.xml"))
    form = await loader.LoadForm(stream);
```

### Rendering bitmaps

Required package: [LayItOut.BitmapRendering](https://www.nuget.org/packages/LayItOut.BitmapRendering)

Rendering form:

```c#
var bitmapRenderer = new BitmapRenderer();
var bmp = bitmapRenderer.Render(form);
bmp.Save("form.png");
```

### Rendering PDFs

Required package: [LayItOut.PdfRendering](https://www.nuget.org/packages/LayItOut.PdfRendering)

Rendering PDF:

```c#
var pdf = new PdfDocument();

var pdfRenderer = new PdfRenderer();
pdfRenderer.Render(form, pdf.AddPage(), new PdfRendererOptions { AdjustPageSize = true });

pdf.Save("form.pdf");
```

### How does the library works

Each of the component implements [`IComponent`](https://github.com/Suremaker/LayItOut/blob/master/src/LayItOut/Components/IComponent.cs) interface which is as follows:

```c#
public interface IComponent
{
	void Measure(Size size, IRendererContext context);
	void Arrange(Rectangle area);

	SizeUnit Width { get; }
	SizeUnit Height { get; }

	Size DesiredSize { get; }
	Rectangle Layout { get; }
	IEnumerable<IComponent> GetChildren();
}
```

The way how the library works is very simple and it consists of three stages:
* **Measurement** - each component is being measured by calling `Measure()` method, where size is a maximum size that can be given to the component to lay out. During this process, the component is responsible for updating it's `DesiredSize`. If component has child components, it's responsible for calling their measurement as well and include it in it's own. The process starts from the root component (the most outer one) and cascades through it's children.
* **Arrange** - after measure, the `Arrange()` method is called on the root component, where area is the area given for the component to arrange. Similarly to previous step, each component is responsible for calling `Arrange()` on it's children, providing them the area where they should be laid out. As the outcome of that step, the component should update it's `Layout` property (as well as all other supporting properties) holding it's actual location and dimensions.
* **Rendering** - after arrange, the rendering process starts where specific implementation (PDF, bitmap or other) uses the arranged layout and support properties to draw actual components on absolute coordinates.

... and that's it!

### Documentation

To learn what can be used in forms, please read [components wiki page](https://github.com/Suremaker/LayItOut/wiki/Components).
