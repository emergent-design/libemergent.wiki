# Library Classes

  * [Buffer<>](#Buffer)
  * Image<>
  * Redis
  * DateTime
  * Logger
  * Path
  * Maths
  * Reverse
  * Type
  * Uuid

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