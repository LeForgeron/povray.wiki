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


<table border="4"><caption>For the following picture</caption>
<tr bgcolor="#FFEECC"><th>thickness : 0.01
<br/>
interparagraph factor : 1.5
<br/>
<br/>
width : 30
<br/>
interline height : -1
</th><th>justification : 1<br/>cut word</th><th>justtification : 0<br/>wrap word</th></tr>
<tr><th bgcolor="#FFEECC">left adjustment : +2</th><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><th bgcolor="#FFEECC">left adjustment : 0</th><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><th bgcolor="#FFEECC">left adjustment : -2</th><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

![Illustration with 6 galley](image/LeForgeronGalley.png "Illustration with 6 galley")

## GSD : Generalised Symetric Difference


