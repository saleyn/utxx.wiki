##Reflectable Enums##

###Reflectable Simple Enum###

The library supports definition of enums that automatically define to/from string conversion function and allow streaming.  That support is provided through ``UTXX_ENUM`` and ``UTXX_ENUMX`` macros that define meta information on an enumerator through the use of C++ preprocessor.

``UTXX_ENUM(SomeEnum, char, A, B, C);``

is semantically equivalent to:

``enum class SomeEnum : char {UNDEFINED, A, B, C};``

**Limitation:**
> Enumerations defined using ``UTXX_ENUM`` cannot have values assigned to them with '='
operator in the definition body of the macro. If you require value assignments, use
``UTXX_ENUMX`` macro documented in the next section below.
``UTXX_ENUM(MyEnumT, A = 0, B, C);`` will still be able to compile, but
``MyEnumT::to_string(MyEnumT::A)`` will return ``"A = 0"`` instead of ``"A"``.

**Example:**
```c++
#include <utxx/enum.hpp>

UTXX_ENUM
(MyEnum, int,
    ValueA,
    ValueB,
    ValueC
);

std::cout << MyEnum() << std::endl;      // Prints: UNDEFINED

MyEnum val = MyEnum::ValueA;
std::cout << "EnumValue:  " << val << std::endl;
std::cout << "FromString: " << MyEnum::from_string("ValueB") << std::endl;

// Iterate over all enum values of MyEnum:
MyEnum::for_each([](MyEnum a)
{ std::cout << "Value: " << a << std::endl; return true; });
```

###Reflectable Simple Enum With Initial Value###

``UTXX_ENUMI(EnumType, StorageType, InitValue, ...)``

In contrast to `UTXX_ENUM()`, this macro allows to define `InitValue` for the
`UNDEFINED` enum member.

```c++
UTXX_ENUMI
(SomeEnum, char, -1,
  A,
  B,
  C
);
```
is semantically equivalent to:

``enum class SomeEnum : char {UNDEFINED = -1, A, B, C};``

###Reflectable Enum With Assigned Values###

In addition to the ``UTXX_ENUM`` the utxx library provides a ``UTXX_ENUMX``
macro in the ``utxx/enumx.hpp`` header file.  This macro allows to define a reflectable
enum that has custom values assigned to its members:

``UTXX_ENUMX(SomeEnum, char, ' ', (A, 'x') (B, 'y') (C));``

is semantically equivalent to:

``enum class SomeEnum : char {UNDEFINED = ' ', A = 'x', B = 'y', C};``

**Example:**
```c++
#include <utxx/enumx.hpp>

UTXX_ENUMX
(MyEnum, int8_t, -1,
    (ValueA, 32)
    (ValueB, 52)
    (ValueC)
    (ValueD, 60)
);

std::cout << MyEnum() << std::endl;      // Prints: UNDEFINED

MyEnum val = MyEnum::ValueA;
std::cout << "EnumValue:  " << val << std::endl;
std::cout << "FromString: " << MyEnum::from_string("ValueB") << std::endl;

// Iterate over all enum values of MyEnum:
MyEnum::for_each([](MyEnum a)
{ std::cout << "Value: " << a.to_string() << std::endl; return true; });
```

###Reflectable Flags###

Similarly to definition of reflectable enums, the utxx library has a macro for defining reflectable enumerated flags.  The header file defining that macro is ``utxx/enum_flags.hpp``.

``UTXX_ENUM_FLAGS(MyFlags, Orange, Apple, Banana);``

is semantically equivalent to:

``enum class SomeEnum : size_t {NONE=0, Orange=1, Apple=2, Banana=4};``

**Example:**
```c++
#include <utxx/enum_flags.hpp>

UTXX_ENUM_FLAGS
(MyFlags, int,
    Orange,
    Apple,
    Banana
);

std::cout << MyFlags() << std::endl;      // Prints: NONE

MyFlags flags(MyFlags::Orange, MyFlags::Apple);
cout << "Flags    : " << flags << endl;                                         // Flags    : Orange|Apple
cout << "HasApple : " << flags.has(MyFlags::Apple)  << endl;                    // HasApple : 1
cout << "HasBanana: " << flags.has(MyFlags::Banana) << endl;                    // HasBanana: 0
cout << "HasAll   : " << flags.has_all(MyFlags::Apple|MyFlags::Banana) << endl; // HasAll   : 0
cout << "FromStr  : " << MyFlags::from_string("Apple | Banana") << endl;        // FromStr  : Apple|Banana
```