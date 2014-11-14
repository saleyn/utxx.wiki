##Reflectable Enums##

The library supports definition of enums that automatically define to/from string conversion function and allow streaming.  That support is provided through a ``UTXX_DEFINE_ENUM`` macro that defines meta information on an enumerator through use of C++ preprocessor.

**Limitation:**
> Enumerations cannot have values assigned to them with '=' operator in the definition body of the macro.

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
{ std::cout << "Value: " << a.to_string() << std::endl; return true; });
```