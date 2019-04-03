# render::drawLayer(layer * lyr, point loc)
***

## Description
Draws the layer
sets fill color, then draws fill 
sets line color, then draws line

* lyr is the layer to be drawn
* loc is the location to draw it.


## Use

```
layer lyr;

lyr.pnts.push_back(point{1,1,0,1});
lyr.pnts.push_back(point{1,-1,0,1});
lyr.pnts.push_back(point{-1,-1,0,1});
lyr.pnts.push_back(point{-1,1,0,1});

triangle tri;
tri.a=point{1,1,0,1};
tri.c=point{1,-1,0,1};
tri.b=point{-1,-1,0,1};
lyr.tris.push_back(tri);

tri.a=point{1,1,0,1};
tri.c=point{-1,1,0,1};
tri.b=point{-1,-1,0,1};
lyr.tris.push_back(tri);

lyr.fill({255,255,255,255});
lyr.line({0,0,0,255});

render r;
r.drawLayer(lyr, 100,100);
```