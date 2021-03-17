The MTX-converted XML files are structured as follows:
```xml
<?xml version="1.0" encoding="utf-8"?>
<mtx>
  <sheet>
    <text>
      Totally!<wait value="30" /> That hairstyle
      is like so outdated.<arrow /><clear />You see anyone else
      sporting your goofy hair?<arrow />
    </text>
    <text>
      This <color value="0">easygoing boy</color>
      with a faint smell
      of beetles!<arrow />
    </text>
  </sheet>
  <sheet>
    <text>
      This clownfish ain't "herring" a word
      I'm sayin'.<arrow />
    </text>
    <text>
      That'd mean he's sleeping too... And
      he and I are definitely not sleeping
      together.<arrow />
    </text>
  </sheet>
</mtx>
```

## Text

Be aware of the following when editing text:

* Ampersands (&) and the less-than sign (<) must be escaped by using the escape characters `&amp;` and `&lt;` respectively.

## Supported Elements

The following elements are supported in each text element in the XML file.

`<arrow />`

Shows the arrow and waits for user input before proceeding.

`<clear />`

Erases all currently displayed characters.

`<color value="n">...</color>`
<br>or<br>
`<color value="n" />`

Changes the color of the specified characters to the color specified by n. n can be any number 0-65535. If no end tag is provided, the color applies to all the following characters.

`<speed value="n" />`

Sets the text speed to the value specified by n. Similar to wait but applies to all the following characters. n can be any number 0-65535.

`<wait value="n" />`

Waits an amount of time specified by n before showing the following characters. n can be any number 0-65535.