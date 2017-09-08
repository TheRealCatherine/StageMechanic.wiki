Initial thoughts regarding stage definition files:

Something like this:

`Block {`
  `type: ice`
  `initial-pos: 943,2034,40`
`}`

`Block {`
  `type: stone`
  `initial-pos: 938,93,04`
`}`

with Block having a definition something like:

`Block {`
   `id: string || generated uuid - default: generated id`
   `parent: string || uuid || null/empty - default: null`
   `type: enum {normal, ice, heavy, stone, sprint, etc...} - default: normal`
   `visible: bool - default: true`
   `phantom: bool - default: false`
   `virtual: bool - default: false`
   `proxyFor: null || string || uuid - default: null`
   `initial-pos: int,int,int (x,y,z) - default: 0,0,0`
   `pos: int,int,int (x,y,z) - default: 0,0,0`
   `initial-size: int,int,int (h,w,d) - default: 100,100,100`
   `size: int,int,int (h,w,d) - default: 100,00,00`
   `physics: enum {normal, ignore, reverseNormal, etc...} - default: normal`
   `skin: null || image file - default: null`
`}`

the parent property will be used to allow non-standard block shapes in later iterations. Any number of children may be assignable to a parent block (which may be a 0,0 invisible block) and the whole set of children only moveable if all children are movable.

A normal block, as we know it from Catherine, would be 100h,100w,100d - its very unlikely we would need blocks smaller than 1/100th of a normal block as we extend the application and even if so this would be easy to refactor later.