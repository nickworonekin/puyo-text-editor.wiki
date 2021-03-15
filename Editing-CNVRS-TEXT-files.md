# Editing CNVRS-TEXT files
The CNVRS-TEXT-converted XML files are structured as follows:
```xml
<?xml version="1.0" encoding="utf-8"?>
<cnvrsText>
  <sheet name="en">
    <text name="manzai_003_004A_020" id="1117200735" font="Font_1_36_b_L12" layout="Layout_Left_Middle_CompressWidth">
      Do you appear out of thin air when people say the word "creeper"?
    </text>
    <text name="ADV_UNLOCK_INFO_100" id="2359379631" font="Font_1_42_b_L24" layout="Layout_Left_Middle_CompressWidth_AutoLineFeed">
      Achieved <color name="Orange" value="FFFF6C00">100%</color> completion in
      Adventure mode!
    </text>
    <text name="ADV_UNLOCK_INFO_AREA" id="3321794959">
      <var name="adv_UNLOCK_AREA" /> Area now available!
      Press <image name="button_left_shoulder" />/<image name="button_right_shoulder" /> to navigate.
    </text>
    <text name="character_name35" id="2031423587" font="Font_1_70" layout="Layout_Left_Middle_CompressWidth">
      Yu &amp; Rei
    </text>
  </sheet>
  <fonts>
    ...
  </fonts>
  <layouts>
    ...
  </layouts>
</cnvrsText>
```

## Text

Be aware of the following when editing text:

* Ampersands (&) and the less-than sign (<) must be escaped by using the escape characters `&amp;` and `&lt;` respectively.

### Attributes

Unless necessary, you should not edit the attributes for the text elements.

| Name | Description
| - | -
| name | Name of the text.
| id | Unique identifier for the text.
| font | The font listed in the `<fonts>` section associated with this text. This attribute may not be present.
| layout | The layout listed in the `<layouts>` section associated with this text. This attribute may not be present.

### Supported Elements

The following elements are supported in each text element in the XML file.

`<color name="k" value="n">...</color>`

Changes the color of the specified characters to the color specified by n and the color name specified by k. n is a hex color in the format AARRGGBB. Note that this color is applied using the multiply blend mode. As such, the color will only appear as intended if the original text was in white.

`<var name="n" />`

Writes the value of the variable with the specified name n.

`<image name="n" />`

Shows an image (usually a controller button or keyboard key) with the specified name n.

## Fonts
The fonts listed in this file aren't used. Editing these will have no effect on what you see in-game.

`<typeface>`

Sets the typeface this font uses.

`<size>`

Sets the size of the font.

`<lineSpacing>`

Sets the spacing between lines of text.

`<unknown1>`

Unknown what this value is used for.

`<color>`

Sets the color of the text using a hex color in the format AARRGGBB.

`<unknown2>`

Unknown what this value is used for.

`<unknown3>`

Unknown what this value is used for.

`<unknown4>`

Unknown what this value is used for.

## Layouts
The layouts listed in this file aren't used. Editing these will have no effect on what you see in-game.

`<textAlignment>`

Sets the text alignment. The value can be `left`, `center`, or `right`.

`<verticalAlignment>`

Sets the vertical alignment. The value can be `top`, `middle`, or `bottom`.

`<wordWrap>`

Sets whether word wrapping should be enabled. The value can be `true` or `false`.

`<fit>`

Sets how text should be resized when it exceeds the bounds of its container. The value can be `none`, `scaleDown`, or `condense`.