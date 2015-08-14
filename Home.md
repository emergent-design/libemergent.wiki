# Library Classes

  * [Buffer<>](#buffer)
  * [Image<>](#image)
  * [Redis](#redis)
  * [ResetEvent](#resetevent)
  * [DateTime](#datetime)
  * [Logger](#logger)
  * [Path](#path)
  * [Maths](#maths)
  * [Reverse](#reverse)
  * [String](#string)
  * [Type](#type)
  * [Uuid](#uuid)
  * [Profile](#profile)
  * [Clap](#clap)

Since `unsigned char` is a very useful type for image processing (or anything dealing with binary data) and therefore the library typedefs `unsigned char` to `byte` which is quicker to type and looks tidier.

The library uses a header naming convention where an ".hpp" file contains the implementation whereas an ".h" file has an underlying ".cpp" source file. If you only use parts of the library represented by ".hpp" files then you will not need to link libemergent into your application.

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

The `Image` class supports a number of types (the default being byte) along with a set of depths such as 8-bit greyscale and 24-bit RGB. It provides raw access to the pixel data as a contiguous block which makes it simpler to implement image processing algorithms based around it.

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

### RedisMultiplexer.hpp

This is a thread-safe implementation which maintains a single Redis connection. It supports automatic [pipelining](http://redis.io/topics/pipelining) of concurrent calls. Since `RedisMultiplexer` is derived from `Redis` it is identical in use and contains all of the same helper functions.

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

## ResetEvent

Threading helper capable of acting as a manual and auto reset event.


## DateTime

Basic wrapper around a time_t representing a UTC timestamp. Contains methods for converting to/from ISO 8601 and for incrementing/decrementing the timestamp.

```cpp
#include <emergent/DateTime.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    auto time = DateTime::Now().AddDays(4).AddSeconds(21);

    cout << time.FormatISO() << endl;
}
```

## Logger

The class `logger` is a singleton that can be initialised with multiple sinks for directing log output. The header also provides macros for logging.

```cpp
#include <emergent/logger/Logger.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    // Logs to std::cout
    logger::instance().add(new sink::console());

    // Will also log to syslog (only available on linux)
    logger::instance().add(new sink::syslog());

    ...

    // Simple logging macro 
    LOG(info, "Something happened here");

    // Formatted logging macro (based on tinyformat)
    FLOG(error, "There was an error: %s", errorString);
}
```


## Path

This is a helper for manipulating paths, checking their status, iterating over directories and creation/deletion. It borrows from the [boost](http://www.boost.org/) filesystem implementation.

NOTE: The backend is only implemented for linux at this time. It may not be worth completing since a [filesystem technical specification](http://isocpp.org/blog/2013/06/new-paper-n3693-working-draft-technical-specification-file-system-beman-daw) is being developed as part of the C++ standards which would render it redundant.

```cpp
#include <emergent/Path.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    // Initialise a path to a directory
    Path path = "/home";

    // Paths can be concatenated
    path = path / "test";

    // Iterate over directory "/home/test"
    for (auto &child : path.children())
    {
        // Check if child is a file
        if (child.file())
        {
            cout << child.filename() << endl;
        }
    }
}
```

## Maths

The Maths class contains a few static helper functions:

  * `clamp` for clamping values of one type within the numeric limits of another.
  * `nrand` for generating a normalised pseudo-random number (0.0 to 1.0).
  * `cosine` and `sine` lookup functions for positive integer angles in degrees.

## Reverse

A wrapper for STL containers that will switch the begin/end for rbegin/rend so that they can be used in a range-based for loop.

```cpp
#include <emergent/Reverse.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    vector<string> values = { "a", "b", "c" };

    for (auto &s : reverse(values))
    {
        // Will print out "c" first 
        cout << s << endl;
    }
}
```

## String

The String class is simply a container for some static helper functions:

  * `demangle` will demangle a function name (gcc only).
  * `load` will load an entire file into a std::string.
  * `save` will save a std::string to a file (overwriting a file if it already exists).
  * `explode` will split a string at the specified delimiters and return a `std::vector<std::string>`.
  * `lowercase` will transform a string to lowercase.
  * `hyphenate` will return a lowercase hyphenated string from a camel-cased one (for example, given "HelloWorld" it would return "hello-world").
  * `trim` will trim a specified character from both ends of a string.
  * `format` acts as a wrapper around `snprintf`.


## Type

A system for registering types and allowing new instances to be constructed by string name.

```cpp
#include <emergent/Type.hpp>
using namespace emergent;

class Base {};
class Derived : public Base {};

REGISTER_TYPE(Base, Derived)

int main(int argc, char *argv[])
{
    unique_ptr<Base> instance = Type<Base>::Create("Derived");
}
```

## Uuid

Creates a [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier) using the [std::mersenne_twister_engine](http://en.cppreference.com/w/cpp/numeric/random/mersenne_twister_engine) to generate random numbers. 

```cpp
#include <emergent/Uuid.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    Uuid id;

    // Convert to its canonical form (xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx)
    // where 'y' is one of 8, 9, a or b
    cout << id.to_string() << endl;

    // Alternatively convert to a std::vector<byte>
    for (auto &b : id.to_binary())
    {
        ...
    }
}
```


## Profile

A simple, lightweight profiler that uses a [concurrent queue](https://github.com/cameron314/concurrentqueue) to store readings in a lock-free and yet thread-safe manner. This means that the profiler itself should provide very little overhead and therefore could be left enabled in production. The Aggregator generates and stores the statistics at regular, configurable intervals. The storage class can be extended so that results can be written wherever you wish.

Please note that the built-in storage classes have an additional dependency on [libentity](https://github.com/emergent-design/libentity) which is used for serialisation of aggregated statistics.

```cpp
#include <emergent/profile/Profile.hpp>
using namespace emergent::profile;

int main(int argc, char *argv[])
{
    // Initialise the profile aggregator with a unique ID for this process and the type of 
    // storage required. Time between aggregations will be 1000ms in this example.
    if (!Aggregator::Instance().Initialise("my-process", make_unique<ConsoleStorage>(), 1000))
    {
        cout << "Problem initialising aggregator" << endl;
        return -1;
    }

    const int THREADS = 50;
    thread t[THREADS];

    for (int i=0; i<THREADS; i++)
    {
        t[i] = thread([](){
            for (int i=0; i<500; i++)
            {
                // Profile the sample codeblock called from many threads. When the instance 
                // goes out of scope the time between construction and destruction is logged.
                Profile p = { "my-codeblock" };
                this_thread::sleep_for(milliseconds(10));
            }
        });
    }

    for (int i=0; i<THREADS; i++) t[i].join();

    return 0;
}
```

## Clap

A basic command-line argument parser with a fluent interface.
 * Supports short (-h) and long (--help) option names.
 * Handles positional arguments.
 * Generates formatted usage text.
 * Binds to variables for value retrieval (bool, string and numeric types).

```cpp
#include <emergent/profile/Clap.hpp>
using namespace emergent;

int main(int argc, char *argv[])
{
    bool help       = false;
    long iterations = 100;
    string mode     = "normal";
    string path     = "";
    
    Clap clap;
    clap['h'].Name("help") .Describe("display this help information")     .Bind(help);
    clap['i']              .Describe("numeric value without a long name") .Bind(iterations);
    clap['m'].Name("mode") .Describe("simple string bind")                .Bind(mode);
    clap[1].Name("path")   .Describe("first positional argument")         .Bind(path);
    
    // Invoke the parser
    clap.Parse(argc, argv);
    
    if (help)
    {
        // Print usage text to std::cout
        clap.Usage(cout, argv[0]);
        return 0;
    }
    
    // ...
    
    return 0;
}
```

which will display the following usage text

```
usage: process-name [options] <path>

  <path>              first positional argument
                       
  -h, --help          display this help information
  -i <value>          numeric value without a long name
  -m, --mode=<value>  simple string bind
```

If an option is referred to multiple times in a single command-line then only the final one will apply; however if you bind
to a ```std::vector<>``` then every value for that option type will be stored in order. Additionally you can bind to a function 
that accepts a string value.

Clap will throw exceptions under the following conditions:

  * Unknown option.
  * Expected value missing for a non-flag option.
  * Incorrect value type (for example, attempting to pass a string to a numeric option).
  * An option that has not been bound to a variable will except when used.
  * Duplicate short name, long name or position.