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
Prefer [sfutil.ConvertHexToRGBA()](https://github.com/Shadowfen/LibSFUtils/wiki/SFUtils_Color#converthextorgba) as it is more flexible.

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

# The SF_Color Object

## SF_Color:New(pr, pg, pb, pa)
**function SF_Color:New(pr, pg, pb, pa)**

Create a color object.<br>
This is a storage container for:
* hex - a 6-character hex representation of the RGB color
* rgb - a table containing the float values for r, g, b, a  (values btwn 0-1)with some handy related functions.

Why not use the already existing ZO_ColorDef? The intention is to have an object
which does not do as much calculation behind the scenes with every use - with the
intention of optimizing speed at the expense of a little extra memory.
The capability to convert between one and the other is provided.

Parameters options:
* pr, pg, pb, pa - The RGB floats between 0-1.
  Missing (nil) rgba values will be set to 1.
* pr - The hex value (6-character string rrggbb) to set the color to.
* pr - The hex value (8-character string aarrggbb) to set the color to.
* pr - Another SF_Color object to copy values from.
* pr - A ZO_ColorDef to copy/calculate values from.



