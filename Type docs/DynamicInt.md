# [DynamicInt](https://github.com/KliqxTV/LaquaiLib/blob/master/LaquaiLib/Primitives/DynamicInt.cs "DynamicInt.cs")

`DynamicInt` is a `struct` designed to replicate all functionality of a traditional integer type without the limitations of maximum or minimum values or losing precision at some astronomically huge value.

## Features
At the heart, `DynamicInt` is just a bunch of `stackalloc`ated bytes. Starting with exactly `nint.Size` of those just for simplicity, you can use an instance of it as you would one of any other primitive numeric type.

To facilitate this, `DynamicInt` implements all of the 16 billion interfaces the other numeric primitives. Whenever consuming code chooses, it may
* convert an instance of `DynamicInt` to any other primitive numeric type,
* convert an instance of any other primitive numeric type to `DynamicInt` (almost all of which are implicit conversions),
* parse a `string` into an instance of `DynamicInt` or format an instance of `DynamicInt` to a `string` (using format strings like you would with any other primitive numeric type),
* convert an array of any primitive numeric type to `DynamicInt` (most useful probably being `byte[]`) or vice versa,
* perform integer math or bit manipulation on `DynamicInt` where the argument may itself be a `DynamicInt` or any other primitive type,
* construct the `DynamicInt`'s represented number's `string` representation.

## Performance
Obviously, reaching the intrinsic speed of the other primitive numeric types is not possible, considering even a simple addition requires bounds checking on the current instance and potentially resizing the internal byte array. (To mitigate some of this, constructors of `DynamicInt` allow overriding the initial capacity.)

An example: Assume an instance of `DynamicInt` that was created using the value `0xFFFF_FFFF_FFFF_FFFF` and some default instantiation in a 32-bit process (i.e. starting and current capacity is 64 bits). Evaluating `instance + 1` creates a new instance of `DynamicInt` (as would addition with any other primitive numeric type) with the capacity of the previous instance plus `nint.Size`. As such, while the first instance can accomodate the usual `2^64 - 1`, the second instance can accomodate `2^96 - 1` different values; that is, the capacity is not doubled, it is merely expanded by one additional `nint.Size`.

## Examples
```csharp
DynamicInt a = 123; // implicit conversion from int
DynamicInt b = 456UL; // implicit conversion from ulong
var c = (DynamicInt)789; // explicit conversion from int
var d = new DynamicInt(123); // int constructor overload
var e = DynamicInt.Parse("123"); // DynamicInt.Parse call

// TODO: TBA more examples
```

## Remarks
// TBA