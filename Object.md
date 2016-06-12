[Hgpovray](Hgpovray)
***
# Object

## Access to data of mesh (including mesh2)

- Returns the number of triangles in the mesh
```
get_triangle_count( MESH )
```

- Returns the number of vertices in the mesh
```
get_vertex_count( MESH )
```

- Returns the number of normal vectors in the mesh
```
get_normal_count( MESH )
```

- Returns the number of uv vectors in the mesh
```
get_uv_count( MESH )
```

- Returns the vertex vector that corresponds to the given index value (starting from 0)
```
get_vertex( MESH, INDEX )
```

- As get_vertex, but returns a normal vector
```
get_normal( MESH, INDEX )
```

- As get_vertex, but returns an uv vector (2D)
```
get_uv( MESH, INDEX )
```

- Returns a vector containing index values to vertices for the triangle number INDEX (starting from 0). This can be used to read the three vertices of the triangle calling get_vertex() with each vector component
```
get_vertex_indices( MESH, INDEX )
```

- The same as get_vertex_indices(), but returns indices to the normal vectors of the triangle number INDEX
```
get_normal_indices( MESH, INDEX )
```

- The same as get_vertex_indices(), but returns indices to the uv vectors of the triangle number INDEX
```
get_uv_indices( MESH, INDEX )
```

- Tells whether the triangle number INDEX is smooth or not.
```
is_smooth_triangle( MESH, INDEX )
```

## Access to part of compound object

Compound objects can be made of:
- Constructive Solid Geometry (CSG : difference, union, merge, intersection)
- Generalised Symetric Difference (GSD: interunion, intermerge)

### Data access

The `children` function take an object as parameter, and return the number of first level sub-objects in it.

- if parameter is not compound compatible, it returns -1

### Getting a copy of an object inside a compound object

A small SDL extension, to retrieve the object inside an existing compound object (CSG or GSD).

```
child { CSG_Object_ID }( Index )
```

The index start at 0 for the first child of the CSG. Only the first level of the CSG is explored (recursion in CSG structure must be handled the same way: with recursion).

It is recommended to use `children( CSG_Object_ID )` to check the object first, as `child` generates an error whenever:
- the object is not compound
- the index is out of bound in regard to the number of first level subobject in the compound object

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

```
RANGE: (NUMBER|VECTOR)[,RANGE]
VECTOR: <NUMBER, NUMBER>
NUMBER: number of intersection, negative number are added to total number of object+1
```

![GSD](image/LeForgeronGSD.png "GSD") 

The minimal number of objects is three. 

### Interunion

syntax is
```
interunion { 
  OBJECTS...
  [range{ RANGE } ]*
  [OBJECT_MODIFIERS...] 
 }
```
![Interunion](image/LeForgeronInterunion.png "Interunion")
```
#version 3.7;
global_settings { assumed_gamma 1.0 }

camera { location -560*z
         direction z
         up y
         right image_width*x/image_height
         angle 5
       }

#include "colors.inc"

interunion{
#for(i,0,359.99,60)
#local pos= vrotate(6*x,i*z);
            cylinder { pos-z,pos+31*z,10 texture { pigment { color CH2RGB(i) filter 0.45 } } }
#end
            range { <2,4> }
            clipped_by {cylinder { 30*z,0, 20  } }
          }

box { 30*z-20*x-20*y, 30*z+20*x+20*y texture { pigment { color White }}}

light_source { 10*<0,0,-20>, 0.9 }
light_source { 10*<-5,10,-50>, 0.9 }
light_source { 10*<-10,10,-50>, 0.9 }
light_source { 10*<5,10,-50>, 0.9 }
light_source { 10*<10,10,-50>, 0.9 }
```

### Intermerge

syntax is

```
intermerge { 
  OBJECTS...
  [range{ RANGE } ]*
  [OBJECT_MODIFIERS...] 
 }
```
![Intermerge](image/LeForgeronIntermerge.png "Intermerge")
```
#version 3.7;
global_settings { assumed_gamma 1.0 }

camera { location -560*z
         direction z
         up y
         right image_width*x/image_height
         angle 5
       }

#include "colors.inc"

intermerge{
#for(i,0,359.99,60)
#local pos= vrotate(6*x,i*z);
            cylinder { pos-z,pos+31*z,10 texture { pigment { color CH2RGB(i) filter 0.45 } } }
#end
            range { <2,4> }
            clipped_by {cylinder { 30*z,0, 20  } }
          }

box { 30*z-20*x-20*y, 30*z+20*x+20*y texture { pigment { color White }}}

light_source { 10*<0,0,-20>, 0.9 }
light_source { 10*<-5,10,-50>, 0.9 }
light_source { 10*<-10,10,-50>, 0.9 }
light_source { 10*<5,10,-50>, 0.9 }
light_source { 10*<10,10,-50>, 0.9 }
```

## Lemon

syntax is
```
lemon { 
  <Base_Point>, Base_Radius, <Cap_Point>, Cap_Radius, Inner_Radius [open]
  [OBJECTS_MODIFIERS...] 
 } 
```
![Lemon](image/LeForgeronLemon.png "Lemon")
```
#version 3.7;
global_settings { assumed_gamma 1.0 }

camera { location -560*z
         direction z
         up y
         right image_width*x/image_height
         angle 5
       }

#include "colors.inc"

lemon { -18*y-10*x, 0, 18*y-10*x, 0, 30 texture { pigment { color CH2RGB(30) filter 0.45 } } }
lemon { +10*x+1*y, 5, 18*y+10*x, 0, 15 texture { pigment { color CH2RGB(100) filter 0.45 } } }
lemon { -1*y+10*x, 5, -18*y+10*x, 5, 15 texture { pigment { color CH2RGB(150) filter 0.45 } } }

box { 10*z-20*x-20*y, 10*z+20*x+20*y texture { pigment { color White }}}

light_source { 10*<0,0,-20>, 0.9 }
light_source { 10*<-5,10,-50>, 0.9 }
light_source { 10*<-10,10,-50>, 0.9 }
light_source { 10*<5,10,-50>, 0.9 }
light_source { 10*<10,10,-50>, 0.9 }

```
