# Library Classes

  * [Buffer<>](#Buffer)
  * [Image<>](#Image)
  * Redis
  * DateTime
  * Logger
  * Path
  * Maths
  * Reverse
  * Type
  * Uuid

Each of the examples below assumes you are already `using namespace emergent;`. Since `unsigned char` is a very useful type for image processing and anything else dealing with binary data the library typedefs `unsigned char` to `byte` which is quicker to type and looks tidier.

## Buffer<>

A Buffer is a container primarily used as storage for the Image class but can be useful elsewhere.

```cpp
#include <emergent/struct/Buffer.hpp>

{
    // Create buffer of size 256
    Buffer<byte> buffer(256);
    
    // Assign all values in the buffer to 255
    buffer = 255;

    // Implicitly casts to byte* to give raw access to the underlying data
    byte *b = buffer;
}
```

## Image<>

The Image class supports a number of types (the default being byte) along with a set of depths such as 8-bit greyscale and 25-bit RGB. It provides raw access to the pixel data as a contiguous block which makes it simpler to implement image processing algorithms based around it.

```cpp
#include <emergent/image/Image.hpp>

{
    // Standard greyscale byte image
    Image<byte> grey;
    
    // Colour byte image (24-bit, RGB)
    Image<byte, rgb> colour;

    // Greyscale floating-point image
    Image<double> floating;

    // Load from file (utilises the [freeimage](http://freeimage.sourceforge.net) library)
    if (grey.Load("test.png"))
    {
        // Implicitly cast to byte* to give raw access to the underlying data
        byte *g  = grey;
        int size = grey.Size();

        // Simple inversion of pixel values
        for (int i=0; i<size; i++, g++)
        {
            *g = 255 - *g;
        } 

        // Assign the greyscale image to the colour one, the data will be copied
        // such that each channel (RGB) contains the same values.
        colour = grey;
    }
}
```
