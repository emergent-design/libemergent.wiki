# Library Classes

  * [Buffer<>](#buffer)
  * [Image<>](#image)
  * [Redis](#redis)
  * DateTime
  * Logger
  * Path
  * Maths
  * Reverse
  * Type
  * Uuid

Since `unsigned char` is a very useful type for image processing and anything else dealing with binary data the library typedefs `unsigned char` to `byte` which is quicker to type and looks tidier.

## Buffer<>

A `Buffer` is a container primarily used as storage for the `Image` class but can be useful elsewhere.

```cpp
#include <emergent/struct/Buffer.hpp>

using namespace emergent;

int main(int argc, char *argv[])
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

The `Image` class supports a number of types (the default being byte) along with a set of depths such as 8-bit greyscale and 25-bit RGB. It provides raw access to the pixel data as a contiguous block which makes it simpler to implement image processing algorithms based around it.

```cpp
#include <emergent/image/Image.hpp>

using namespace emergent;

int main(int argc, char *argv[])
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

## Redis

The Redis classes act as a wrapper around the [hiredis](https://github.com/redis/hiredis) C library. They deal with connections and handling the lifetime of `redisReply` structures.

### Redis.hpp

This contains the base `Redis` class which deals with synchronous connections and provides a simple `Command` function that allows you invoke any Redis command. It takes the same arguments as the hiredis `redisCommand` as in the example below. The class also contains many helper functions for invoking standard Redis commands.

```cpp
#include <emergent/redis/Redis.hpp>

using namespace emergent::redis;

int main(int argc, char *argv[])
{
    Redis redis;

    if (redis.Initialise(false, "127.0.0.1", 6379))
    {
        // Invoke any Redis command
        auto reply = redis.Command("GET %s", "mykey");

        // The Reply class contains helper functions for retrieving string, numeric and 
        // array values from a Redis response.
        cout << "Value at 'mykey' was " << reply.AsString() << endl;

        // There are helper functions to achieve the same
        string value = redis.Get("mykey");
    }
}
```

### RedisBinBag.hpp

Since Redis is binary safe, `RedisBinBag` is derived from the `Redis` class and adds functions specifically for handling binary data. It can be used to store/retrieve images of type `Image<>` and other binary data stored as either `Buffer<>` or `std::vector<>`.

### Subscription.hpp

The standard `Redis` class supports the `PUBLISH` command but subscriptions require a different approach. The `Subscription` class wraps some of the asynchronous hiredis functionality to provide a C++11 friendly interface. It takes a `std::function` for the message callback so lambdas can be used. It also owns the event loop required by hiredis but is not itself threaded, therefore the event loop needs to be driven from the thread that owns a `Subscription` instance via the `Listen` function.

```cpp
#include <emergent/redis/Subscription.hpp>

using namespace emergent::redis;

int main(int argc, char *argv[])
{
    Subscription sub;

    // Initialise with a callback function, no channels and default
    // connection parameters.
    sub.Initialise([](string channel, string message) {
        cout << channel << ": " << message << endl;
    });

    // Add a channel subscription
    sub.Add("mychannel");

    while (true)
    {
        // Drive the event loop
        sub.Listen();
        this_thread::sleep_for(milliseconds(10));
    }
}
```