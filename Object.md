[Hgpovray](Hgpovray)
***
# Object

## Galley

Similar to text, with formatting as traditional printing galley.

Syntax is

```
 galley {
 ttf FONT_NAME "string of text" <thickness, interparagraph factor, justification>, < width, interline height, left adjustment> 
 [OBJECT_MODIFIERS]
 }

 galley {
 internal FONT_NUMBER "string of text" <thickness, interparagraph factor, justification>, < width, interline height, left adjustment> 
 [OBJECT_MODIFIERS]
 }
```
-    `ttf` **FONT_NAME**, `internal` **FONT_NUMBER** and **thickness** are identical to the ones for `text{}`.
-    **width** is the desired width of the text on which to fold the text
-    **interline height** is the leading of the text, on the y direction. Traditional value should be -1.
-    **left adjustment** is the adjustement on the left margin when folding the text past the first line of a paragraph.
-    **interparagraph factor** is a multiplier of the interline height when a "\n" is encountered.
-    **justification** is 0 or less for word wrapping (do not cut words, ragged right side, width can be overruled), any positive value for letter folding (cut words, enforce the width)
-    the **string of text** can use \n to start a new paragraph. 

For the following picture, thickness : 0.01, interparagraph factor : 1.5, width : 30, interline height : -1, and 

Left adjustement | Justification : 1, cut Word | Justification : 0, wrap Word
--:|:--:|:--:
**+2**|  |
**0**|  |
**-2**|  |


![Illustration with 6 galley](image/LeForgeronGalley.png "Illustration with 6 galley")

## GSD : Generalised Symetric Difference


