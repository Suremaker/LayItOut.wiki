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

### Documentation

To learn what can be used in forms, please read [components wiki page](https://github.com/Suremaker/LayItOut/wiki/Components).
