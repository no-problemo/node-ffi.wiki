Most of the API's in `node-ffi` changed in `v1.x` to be more concise.

The main change is that the old `Pointer` class has been completely removed, in favor of using official Node `Buffer` objects _everywhere_. The `Pointer` class had some additional functionality over vanilla Buffers, so [`ref`](https://github.com/TooTallNate/ref) was written to iron out those differences.

`ref` also introduces a ["type" system](https://github.com/TooTallNate/ref#the-type-interface), which allows you to classify the data inside a Buffer as an `int`, or `char *`, etc. So now `node-ffi` uses these "type" objects when defining FFI functions:

``` js
var ref = require('ref')
var ffi = require('node-ffi')

// the "int" type
var int = ref.types.int

// create an FFI'd "abs(3)" function
var absPtr = ffi.DynamicLibrary().get('abs')
var abs = ffi.ForeignFunction(absPtr, int, [ int ])

// and invoke!
abs(-1)   // ← 1
abs(-123) // ← 123
```

More soon!