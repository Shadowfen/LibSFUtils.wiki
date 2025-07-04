## Color Tables

Convenience color tables Defines values for : junk, normal, fine, superior, epic, legendary as well as some other colors that I commonly use

`LibSFUtils.colors` - master table of colors in both hex and rgb <br>
`LibSFUtils.hex` - an alias table for just the hex color values <br>
`LibSFUtils.rgb` - an alias table for just the rgb color values <br>

# Standalone Color Functions
## colorRGBToHex()
**function sfutil.colorRGBToHex(r, g, b)**

Turn a ([0,1])^3 RGB colour to "ABCDEF" form.
## colorHexToRGBA()
**function sfutil.colorHexToRGBA(colourString)**
Convert "rrggbb" hex color into float numbers.<br>
Prefer sfutil.ConvertHexToRGBA() as it is more flexible.

## ConvertRGBToHex(r, g, b)
**function sfutil.ConvertRGBToHex(r, g, b)**
Turn a ([0,1])^3 RGB colour to "|cABCDEF" form. We could use
ZO_ColorDef to build this, but we use so many colors, we won't do it.<br>
Note: This is NOT the same as the LibSFUtils.colorRGBToHex() function!

## ConvertHexToRGBA()
**function sfutil.ConvertHexToRGBA(colourString)**
Convert a colour from hexadecimal form to {[0,1],[0,1],[0,1]} RGB form.<br>
Note: This is NOT the same as the older LibSFUtils.colorHexToRGBA() function
as it can convert from a variety of hex string formats for colors:<br>
|crrggbb, aarrggbb, and rrggbb

## ConvertHexToRGBAPacked()
**function sfutil.ConvertHexToRGBAPacked(colourString)**
Convert a colour from "|cABCDEF" form to [0,1] RGB form and return them in a table.


