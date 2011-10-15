h3. Overview

node-ffi provides a powerful set of tools for interfacing with dynamic libraries using pure JavaScript in the Node.js environment. It can be used to build interface bindings for libraries without using any C++ code.

h3. The Pointer Class

Central to the node-ffi infrastructure is the Pointer class. While we try our best to hide the gory details of dealing with pointers, in many cases libraries use complex memory structures that require access to allocation and manipulation of raw memory. Pointer provides a way to allocate memory and manipulate raw data structures. A Pointer object is the representation of a process-wide memory address and has methods to read and write typed data from within JavaScript.

``` js
var FFI = require("ffi");
var ptr = new FFI.Pointer(1024);
ptr.putCString("Hello World!");
ptr.getCString(); // "Hello World!"
```

The Pointer itself does not store anything, but simply refers to a memory address.

``` js
ptr.address; // 8437760
```

You can also perform unsafe operations that will crash the interpreter, so be careful!

<pre><code>node> ptr.seek(9999999).getCString();
Bus error
</code></pre>

<b>Constructor</b>
<pre>new Pointer(<i>size</i>);</pre> A new Pointer object will allocate <i>size</i> bytes. This is a essentially an opaque blob of memory. If <i>size</i> is 0, the object will be a null pointer.

<b>Methods</b>

|_. Method |_. Params |_. Description |
| seek | bytes | Returns a cloned pointer (not the allocated area!) advanced by <i>bytes</i> |
| attach | object | Attaches to the passed <i>object</i> to prevent garbage collection |
| isNull | | Returns true if this object is a NULL pointer |
| getUInt8 | [advance?] | Reads a one-byte (8-bit) unsigned integer and returns as a Number |
| putUInt8 | value, [advance?] | Writes a Number as a one-byte (8-bit) unsigned integer |
| getInt8 | [advance?] | Reads a one-byte (8-bit) signed integer and returns as a Number |
| putInt8 | value, [advance?] | Writes a Number as a one-byte (8-bit) signed integer |
| getUInt16 | [advance?] | Reads a two-byte (16-bit) unsigned integer and returns as a Number |
| putUInt16 | value, [advance?] | Writes a Number as two-byte (16-bit) unsigned integer |
| getInt16 | [advance?] | Reads a two-byte (16-bit) signed integer and returns as a Number |
| putInt16 | value, [advance?] | Writes a Number as a two-byte (16-bit) signed integer |
| getUInt32 | [advance?] | Reads a four-byte (32-bit) unsigned integer and returns as a Number |
| putUInt32 | value, [advance?] | Writes a Number as four-byte (32-bit) unsigned integer |
| getInt32 | [advance?] | Reads a four-byte (32-bit) signed integer and returns as a Number |
| putInt32 | value, [advance?] | Writes a Number as a four-byte (32-bit) signed integer |
| getUInt64 | [advance?] | Reads a eight-byte (64-bit) unsigned integer and returns as a String |
| putUInt64 | value, [advance?] | Writes a Number or String as eight-byte (64-bit) unsigned integer |
| getInt64 | [advance?] | Reads a eight-byte (64-bit) signed integer and returns as a String |
| putInt64 | value, [advance?] | Writes a Number or String as a eight-byte (64-bit) signed integer |
| getFloat | [advance?] | Reads a single-precision floating point value and returns as a Number |
| putFloat | value, [advance?] | Writes a Number as a single-precision floating point value |
| getDouble | [advance?] | Reads a double-precision floating point value and returns as a Number |
| putDouble | value, [advance?] | Writes a Number as double-precision floating point value |
| getPointer | [advance?] | Reads a pointer value and returns as a Pointer |
| putPointer | pointer, [advance?] | Writes a Pointer object's address |
| getCString | [advance?] | Reads a variable-length null-terminated string and returns a String |
| putCString | string, [advance?] | Writes a String as a null-terminated string |
| getByte | [advance?] | Reads an "unsigned char" and returns a Number |
| putByte | value, [advance?] | Writes a Number as an "unsigned char" |
| getUChar | [advance?] | Reads an "unsigned char" and returns as a Number |
| putUChar | value, [advance?] | Writes a Numbes as an "unsigned char" |
| getChar | [advance?] | Reads a "char" and returns as a Number |
| putChar | value, [advance?] | Writes a Number as a "char" |
| getUShort | [advance?] | Reads an "unsigned short" and returns as a Number |
| putUShort | value, [advance?] | Writes a Number as an "unsigned short" |
| getShort | [advance?] | Reads a "short" and returns as a Number |
| putShort | value, [advance?] | Writes a Number as a "short" |
| getUInt | [advance?] | Reads an "unsigned int" and returns as a Number |
| putUInt | value, [advance?] | Writes a Number as an "unsigned int" |
| getInt | [advance?] | Reads an "int" and returns as a Number |
| putInt | value, [advance?] | Writes a Number as an "int" |
| getULong | [advance?] | Reads an "unsinged long" and returns as a String if it's 64-bit, Number if it's 32-bit |
| putULong | value, [advance?] | Writes a Number as an "unsigned long" |
| getLong | [advance?] | Reads a "long" and returns as a String it it's 64-bit, Number if it's 32-bit |
| putLong | value, [advance?] | Writes a Number as a "long" |
| getULongLong | [advance?] | Reads an "unsigned long long" and returns as a String |
| putULongLong | value, [advance?] | Writes a Number as an "unsigned long long" |
| getLongLong | [advance?] | Reads a "long long" and returns as a String |
| putLongLong | value, [advance?] | Writes a Number as a "long long" |
| getSizeT | [advance?] | Reads a size_t and returns as a String if it's 64-bit, Number if it's 32-bit |

<i>NOTE:</i> If optional advance parameter is true, the pointer will be moved forward by the number of bytes read or written.

<b>Properties</b>

|_. Property |_. Description |
| address | Returns a Number containing the memory address of the pointer |

h3. The Library Class

The primary API for node-ffi is through the Library class. It is used to specify a dynamic library to link as well as a list of functions that should be available for that library. After instantiation, the object will have a method for each library function specified in the constructor, which can be used to easily call the library code.

<pre><code>var SQLite3 = new FFI.Library("libsqlite3", {
    "sqlite3_open": [ "int32", [ "string", "pointer" ] ],
    "sqlite3_close": [ "int32", [ "pointer" ] ],
    "sqlite3_exec": [ "int32", [ "pointer", "string", "pointer", "pointer", "pointer" ] ],
    "sqlite3_changes": [ "int32", [ "pointer" ]]
});

var dbReturnPtr = new FFI.Pointer(FFI.Bindings.POINTER_SIZE);
SQLite3.sqlite3_open("test.sqlite3", dbReturnPtr);
var dbHandle = dbReturnPtr.getPointer();
</code></pre>

<b>Constructor</b>
<pre>new Library(<i>libraryFile</i>, { <i>functionSymbol</i>: [ <i>returnType</i>, [ <i>arg1Type</i>, <i>arg2Type</i>, ... ], ... ]);</pre> To construct a usable Library object, a libraryFile and at least one function must be defined in the specification.

h3. Common Usage

For the purposes of this explanation, we are going to use a fictitious interface specification for "libmylibrary." Here's the C interface we've seen in it's .h header file:

<pre><code>double    do_some_number_fudging(double a, int b);
myobj *   create_object();
double    do_stuff_with_object(myobj *obj);
void      use_string_with_object(myobj *obj, char *value);
void      delete_object(myobj *obj);
</code></pre>

Our C code would be something like this:

<pre><code>#include "mylibrary.h"
int main()
{
    myobj *fun_object;
    double res, fun;

    res = do_some_number_fudging(1.5, 5);
    fun_object = create_object();

    if (fun_object == NULL) {
      printf("Oh no! Couldn't create object!\n");
      exit(2);
    }

    use_string_with_object(fun_object, "Hello World!");
    fun = do_stuff_with_object(fun_object);
    delete_object(fun_object);
}
</code></pre>

The JavaScript code to wrap this library would be:

<pre><code>var FFI = require("ffi");
var MyLibrary = new FFI.Library("libmylibrary", {
    "do_some_number_fudging": [ "double", [ "double", "int32" ] ],
    "create_object": [ "pointer", [] ],
    "do_stuff_with_object": [ "double", [ "pointer" ] ],
    "use_string_with_object": [ "void", [ "pointer", "string" ] ],
    "delete_object": [ "void", [ "pointer" ] ]
});</code></pre>

We could then use it from JavaScript:

<pre><code>var res = MyLibrary.do_some_number_fudging(1.5, 5);
var fun_object = MyLibrary.create_object();

if (fun_object.isNull()) {
      console.log("Oh no! Couldn't create object!\n");
}
else {
    MyLibrary.use_string_with_object(fun_object, "Hello World!");
    var fun = MyLibrary.do_stuff_with_object(fun_object);
    MyLibrary.delete_object(fun_object);
}
</code></pre>

h3. Output Parameters

Sometimes C APIs will actually return things using parameters. Passing a pointer allows the called function to manipulate memory that has been passed to it.

Let's imagine our fictitious library has an additional function:

<pre><code>void manipulate_number(int *out_number);</code></pre>

Notice that the <i>out_number</i> parameter is an int *, not an int. This means that we're only going to pass a pointer to a value (or passing by reference), not the actual value itself. In C, we'd do the following to call this method:

<pre><code>int outNumber = 0;
manipulate_number(&outNumber);</code></pre>

The & (lvalue) operator extracts a pointer for the <i>outNumber</i> variable. How do we do this in JavaScript? Let's define the wrapper:

<pre><code>var MyLibrary = new FFI.Library("libmylibrary", { ...,
    "manipulate_number": [ "void", [ "pointer" ] ]
});</code></pre>

Note how we've actually defined this method as taking a "pointer" parameter, not an "int32" as we would if we were passing by reference. To call the method, we must first allocate space to store the output data using the Pointer class, then call the function with this Pointer object.

<pre><code>var outNumber = new Pointer(4); // allocate a 4-byte (32-bit) chunk for the output data
MyLibrary.manipulate_number(outNumber);
var actualNumber = outNumber.getInt32();
</code></pre>

Once we've called the function, our value is now stored in the memory we've allocated in <i>outNumber</i>. To extract it, we have to read the 32-bit signed integer value into a JavaScript Number value.

h3. Async Library Calls

node-ffi supports the ability to execute library calls in a different thread using the libeio library. To use the async support, you must mark a call as async when you instantiate it's Library, like so:

<pre><code>var MyLibrary = new FFI.Library({ "mycall": [ "int32", [ "int32" ], { "async": true } ] });</code></pre>

Now a call to the function returns a Node.js EventEmitter instead of the result of the function. When the method returns, the event "success" is emitted. A single argument is passed to the listeners that contains the result of the function call.

<pre><code>MyLibrary.mycall(1234).on("success", function(res) {
   console.log("mycall returned " + res);
});</code></pre>

h3. Structs

To provide the ability to read and write C-style data structures, node-ffi provides the <b>FFI.Struct</b> function generator. It will return a constructor function that can be used to interact with C-style data structures. The <b>FFI.Struct</b> function takes a single parameter, which is an array of 2-member arrays ([type, name] tuples) that describe the structure. The returned function can be used to instantiate new structures for this type. Instances of the struct will have properties that read and write the data structure. Any instance of these acts like a "pointer" type when passed as an argument to a foreign function. Example for <code>gettimeofday</code>:

<pre><code>var TimeVal = FFI.Struct([
    ["long", "tv_sec"],
    ["long", "tv_usec"]
]);
var MyLibrary = new FFI.Library(null, { "gettimeofday": [ "int", [ "pointer", "pointer" ] ]});
var tv = new TimeVal();
lib.gettimeofday(tv.ref(), null);
console.log("Seconds since epoch: " + tv.tv_sec);
</code></pre>

<a name="type-list"></a>

h3. Appendix: Type List

|_. Name |_. C Type |_. Description |
| void | void | Void, only valid for return type (returns nothing) |
| uint8 | uint8_t | One byte, 8-bit unsigned integer |
| int8 | int8_t | One byte, 8-bit signed integer |
| uint16 | uint16_t | Two byte, 16-bit unsigned integer |
| int16 | int16_t | Two byte, 16-bit signed integer |
| uint32 | uint32_t | Four byte, 32-bit unsigned integer |
| int32 | int32_t | Four byte, 32-bit signed integer |
| uint64 | uint64_t | Eight byte, 64-bit unsigned integer |
| int64 | int64_t | Eight byte, 64-bit signed integer |
| float | float | Four byte, 32-bit, single-precision floating point number |
| double | double | Eight byte, 64-bit, double-precision floating point number |
| string | char * | A variable-length, null-terminated string |
| byte | unsigned char | A C-type derived at compile time |
| uchar | unsigned char | A C-type derived at compile time |
| char | char | A C-type derived at compile time |
| ushort | unsigned short | A C-type derived at compile time |
| short | short | A C-type derived at compile time |
| ulong | unsigned long | A C-type derived at compile time |
| long | long | A C-type derived at compile time |
| ulonglong | unsigned long long | A C-type derived at compile time |
| longlong | long long | A C-type derived at compile time |
| pointer | void *, ... | Any pointer |
| size_t | size_t | A C-type derived at compile time |