# render::drawString(Gluint x, GLuint y, const char* string)
***

## Discription
Draws string in font selected prior.
 * x is the x coordinate for draw
 * y is the y coordinate for draw
 * const char * string is the string you wish to draw

## Use

```
std::string str = "Hello World"
int x = 100;
int y = 100;
render r;
r.drawString(x, y, str.c_str());
```
