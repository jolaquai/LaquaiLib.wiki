# DynamicInt

`DynamicInt` is a `struct` designed to replicate all functionality of a traditional integer type without the limitations of maximum or minimum values or losing precision at some astronomically huge value.

At the heart, `DynamicInt` is just a bunch of bytes. Starting with exactly `nint.Size` of those just for simplicity, you can use an instance of it as you would one of any other primitive numeric type.

To facilitate this, `DynamicInt` implements all of the 16 billion interfaces the other numeric primitives. Whenever consuming code chooses, it may
* convert an instance of `DynamicInt` to any other primitive numeric type,
* convert an instance of any primitive numeric type to `DynamicInt`,
* convert an array of any primitive numeric type to `DynamicInt` (most useful probably being `byte[]`),
* convert an instance of `DynamicInt` to an array of any primitive numeric type (most useful probably being `byte[]`),
* perform integer math or bit manipulation on `DynamicInt` where the argument may itself be a `DynamicInt` or any other primitive 