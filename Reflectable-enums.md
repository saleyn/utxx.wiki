##Reflectable Enums##

###Reflectable Simple Enum###

The library supports definition of enums that automatically define to/from string conversion function and allow streaming.  That support is provided through a ``UTXX_DEFINE_ENUM`` macro that defines meta information on an enumerator through use of C++ preprocessor.

``UTXX_DEFINE_ENUM(SomeEnum, A, B, C);``

is semantically equivalent to:

``enum class SomeEnum : int {UNDEFINED, A, B, C};``

**Limitation:**
> Enumerations cannot have values assigned to them with '=' operator in the definition body of the macro. ``UTXX_DEFINE_ENUM(MyEnumT, A = 0, B, C);`` will still be able to compile, but ``MyEnumT::to_string(MyEnumT::A)`` will return ``"A = 0"`` instead of ``"A"``.  If you need enumerations with assigned values, use ``UTXX_DEFINE_ENUMX`` macro documented in the next section below.

**Example:**
```c++
#include <utxx/enum.hpp>

UTXX_DEFINE_ENUM
(MyEnum,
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

###Reflectable Enum With Assigned Values###

In addition to the ``UTXX_DEFINE_ENUM`` the utxx library provides a ``UTXX_DEFINED_ENUMX``
macro in the ``utxx/enumx.hpp`` header file.  This macro allows to define a reflectable
enum that has custom values assigned to its members:

``UTXX_DEFINE_ENUMX(SomeEnum, ' ', (A, 'x') (B, 'y') (C));``

is semantically equivalent to:

``enum class SomeEnum : char {UNDEFINED = ' ', A = 'x', B = 'y', C};``

**Example:**
```c++
#include <utxx/enumx.hpp>

UTXX_DEFINE_ENUMX
(MyEnum, -1,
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

``UTXX_DEFINE_FLAGS(MyFlags, Orange, Apple, Banana);``

is semantically equivalent to:

``enum class SomeEnum : size_t {NONE=0, Orange=1, Apple=2, Banana=4};``

**Example:**
```c++
#include <utxx/enum_flags.hpp>

UTXX_DEFINE_FLAGS
(MyFlags,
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