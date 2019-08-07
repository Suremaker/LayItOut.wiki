
* [Alignment](#alignment)
* [AssetSource](#assetsource)
* [Border](#border)
* [BorderRadius](#borderradius)
* [FontInfo](#fontinfo)
* [FontInfoStyle](#fontinfostyle)
* [HorizontalAlignment](#horizontalalignment)
* [ImageScaling](#imagescaling)
* [SizeMode](#sizemode)
* [SizeUnit](#sizeunit)
* [Spacer](#spacer)
* [TextAlignment](#textalignment)
* [VerticalAlignment](#verticalalignment)

## Alignment

Specifies vertical and horizontal alignment.


**Parse rules:**

* `center` (centered horizontally and vertically)
* `[vertical] [horizontal]` (explicit alignments)


## AssetSource

Asset source.


## Border

Specifies border with size and color.


**Parse rules:**

`[size] [color]` (size as integer, color by name, #RRGGBB or #AARRGGBB format)


## BorderRadius

Specifies border radius.


**Parse rules:**

* `[top left] [top right] [bottom right] [bottom left]`
* `[top] [bottom]`
* `[all corners]`

where all values are floats


## FontInfo

Specifies font definition.


**Parse rules:**

`[font family];[size];[style]` (size is float, style is FontInfoStyle where flags can be combined with `,`)


## FontInfoStyle

Font style where values can be combined.

Enum values: `Regular`, `Bold`, `Italic`, `Underline`, `Strikeout`

## HorizontalAlignment

Enum values: `Left`, `Center`, `Right`

## ImageScaling

Image scaling options.

Enum values: `None`, `Fill`, `Uniform`

## SizeMode

Enum values: `NotSet`, `Absolute`, `Unlimited`

## SizeUnit

Specifies size that can be absolute, not defined or unlimited


**Parse rules:**

* `-` - not set
* `*` - take all free space
* `[absolute]` - absolute value (integer)


## Spacer

Specifies spacer that can be used as margin around component


**Parse rules:**

* `[top] [left] [bottom] [right]`
* `[vertical]` `[horizontal]`
* `[all dimensions]`

where all values are SizeUnits


## TextAlignment

Enum values: `Left`, `Right`, `Center`, `Justify`

## VerticalAlignment

Enum values: `Top`, `Center`, `Bottom`

