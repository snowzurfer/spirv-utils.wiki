Most of the interface is self-explanatory; please refer to `spirv-utils.h` to see the documentation.

Noteworthy functions and their behaviour/design are explained here.

## Design
### `sut::OpcodeStream`
Stream of instructions which can be manipulated via iterators.
### `sut::OpcodeIterator`
Single entry in stream of instructions. Can be used to manipulate the instruction and append new instructions before or after.

The insert functions do not check for syntax of the argument instruction stream.
The insert functions insert new instruction streams in LIFO order.

## Functions
### `sut::OpcodeStream(...)`
* Ctor; parse a module, set up internal state of the object.
* Throw:
  * `sut::InvalidStream`: when the stream of words contains errors.
  * `sut::InvalidParameter`: when the parameters passed to the ctor are not valid.

Example:
```cpp
...
// This throws!
sut::OpcodeStream(nullptr, 0);
...
```

### `sut::OpcodeIterator::Remove()`
* Remove the current instruction
* Throw:
  * `sut::InvalidOperation`: when remove is called more than once or after a replace operation.

Example:
```cpp
...
i.Remove();
// This throws!
i.Remove();
...
```
```cpp
...
i.Replace(instruction_data, count);
// This throws!
i.Remove();
...
```
### `sut::OpcodeIterator::Replace(...)`
* Replace the current instruction with another one or more than one if the passed stream of words contains more than one
* Throw:
  * `sut::InvalidOperation`: when replace is called more than once or after a remove operation.

Example:
```cpp
...
i.Replace(instruction_data, count);
// This throws!
i.Replace(instruction_data, count);
...
```
```cpp
...
i.Remove();
// This throws!
i.Replace(instruction_data, count);
...
```