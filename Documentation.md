# Documentation
Most of the interface is self-explanatory; please refer to `spirv-utils.h` to see the documentation.

Noteworthy functions and their behaviour are explained here.

## Functions
### `sut::OpcodeStream(...)`
* Ctor; parses a module, sets up internal state of the object.
* Throws:
  * `sut::InvalidStream`: when the stream of words contains errors.
  * `sut::InvalidParameter`: when the parameters passed to the ctor are not valid.
Example:
```cpp
// This throws!
sut::OpcodeStream(nullptr, 0);
```
### `sut::OpcodeStream::
