This is the Thyme style guide.  

If you want to submit code, your pull requests will only be accepted if you follow this style. At a minimum you will need to have applied clang format or your changes may not pass the CI checks.  

We provide a clang format file that can be used to apply many of the aspects of this style guide automatically as well as a "format" build target if a version of clang-format is found installed, but things like variable naming you will have to follow yourself.  

We are also aware that not all the existing code may adhere fully to the guide, we'll fix this as bugs are fixed or features are added that touch these files.  

Don't submit pull requests that only fix style.

#### Why Do We Need a Style Guide?

You may ask "Why do we need a style guide"? Afterall, so long as the code is valid C/C++ it will compile and work, let's go wild.  
Three reasons, maintainability, readability and consistency.  

Parts of the style guide may seem overly verbose to seasoned programmers but we want the code to be accessible to those with less experience as well, so we insist that generally you write what you mean rather than the minimum the compiler will accept.  
You also might want to do a drive by contribution that scratches an itch for you, but then someone else needs to understand and maintain that code.  
For consistency, the actual style doesn't matter so much as the fact there is a style and every one follows it all of the time.

#### Naming Cases

These are the different casing styles that are used throughout the code. They will be referred to as these names in the rest of the guide.

* MACRO_CASE
* Capital_Case
* PascalCase
* camelCase
* concatcase
* snake_case

#### General

* C++14 is the minimum language level the code must compile under, but only use features that aid readability or maintainability, not just to type less code and be more productive.
* Indents use spaces, 4 spaces to be exact.
* Lines are up to 125 characters long as it is the longest length GitHub diff viewer supports.

#### Comments

* Use '//' for general comments within classes and functions.
* Use '/** documentation */' blocks outside functions and classes to document their purpose along with doxygen tags as necessary (useful for producing documentation with doxygen).
* Use /// doxygen blocks to do single inline documentation comments.
* In general try and avoid comments after lines except for struct and class members.

```C++
/**
 * This is a description of the functions purpose
 */
void Useful_Function()
{
    // This explains or clarifies some aspect of the function
    return;
}

/**
 * This is a description of the classes purpose
 */
class SomeClass
{
    int m_someMember; // This is a comment on the members purpose.
    int m_otherMember; /// This is a document comment on the members purpose.
}
```

#### Functions

* Functions use capital case for naming.
* Return type is on the same line as the function name.
* Functions taking no parameters should have empty parenthesis unless they are part of a file intended to follow C conventions and allow compilation with a C compiler where they have void.
* Virtual member functions declared in child classes have the virtual identifier to make them easily identified as such.
* Virtual member functions declared in child classes should have the override identifier to check at compile time that they have the correct signature when they override functions in the base class.
* Function calls to functions with many parameters should be laid out like conditional scopes if the line is looking too long.
* Only use abbreviations in function names if they are likely to be well known or obvious. Not everyone will be a native English speaker.

```C++
void Empty_Cpp_Function();

#ifdef __cplusplus
extern "C" {
#endif

void Empty_C_Function(void);

#ifdef __cplusplus
}
#endif

class ChildClass : public BaseClass
{
    virtual void Empty_Virtual_Function() override;
};

void Many_Param_Function(
    param1,
    param2,
    etc
);

```

#### Variables and Typedefs

* Local variables use snake case as do function parameters and plain old data (POD) struct members.
* Class member variables use camel case prefixed by "m_".
* Global variables, use camel case prefixed by "g_".
* Static class member variables use camel case prefixed by "s_".
* Static variables within a function use snake case prefixed by "_".
* Typedefs should use concat case and are suffixed with "_t".
* As with function naming, be conservative with the use of abbreviations.
* Variable names should be at least partly self documenting, avoid brief names apart from things like 'i', 'j' and 'k' in nested for loops and 'it' for standard library container iterators.
* Pointer and reference operators belong to the variable, not the type and certainly not somewhere in between.
* Use C99 standard sized types where fixed sizes are required, `int8_t` in place of `char`, `int16_t` in place of `short`, `int32_t` in place of `long` and 'u' prefixed versions for unsigned types. `char` or `const char` are acceptable where a string or printable characters are being held however.
* In particular, do not use `long` as it varies in size between compilers on 64bit platforms.
* Use `uintptr_t` if you need to treat a pointer as an integer.

```C++
int g_someGlobalVar;
typedef void(*funcptr_t)();
typedef int specialint_t;

int &g_someReference = g_someGlobalVar;
int *g_somePointer = &g_someGlobalVar;

class SomeClass
{
    int m_someMember;
    static int s_someStaticMember;
};

struct SomePODStruct
{
    int some_struct_member;
};

void Some_Function(int some_parameter)
{
    static int _some_static_var;
    int some_local_var;
}
```

#### Classes, Structs and Enums

* Named using pascal case.
* By convention, enum names are suffixed with "Type" though it isn't required.
* Enum entries are named in macro case and by convention are prefixed with some common prefix normally related to the enum name.
* If you have enums that go from 0 in an unbroken ascending order, don't bother specifying values for them, only specify where the pattern is broken.
* Leave a trailing ',' in an enum to make it easier for anyone wanting to expand it.
* Structs should only be used if you want a POD struct, if you want member functions (methods) and/or special constructors or destructors but still want members public, use a class and follow class conventions instead with a public accessor for the member variables.
* For classes where members are intended to be generally public such as 3D math primitives, you can use the struct member naming convention, but still use class rather than struct where class methods are needed.
* Class access level descriptors are indented at the level of the class, not class members.
* Single statement functions should always be declared within a class.
* Small inline functions can either be declared within a class or if there are a lot of them declared with the "inline" keyword in the header outside the class declaration.
* If you think you might ever derive from a class, you should probably declare a virtual destructor so that the correct destructor gets called no matter what type of pointer the class is accessed from. If its to reimplement an existing class within the game, you will need to match whatever the game does until Thyme is standalone.
* Class constructor should used an initialisation list for all variables it is possible for. For long lists, one variable per line.
* Declare methods first, then data members.
* Methods should be declared as constructors and destructors first, then virtual methods, then operator overrides, then normal methods, then static methods.
* Normal member variables should be declared first, then static member variables.

```C++
enum SomeEnumType
{
   SOME_VALUE,
   SOME_WHATEVER,
   SOME_DUNNO,
   SOME_COUNT,
};

enum AnotherType
{
    ANOTHER_INVALID = -1,
    ANOTHER_VALUE,
    ANOTHER_TEST,
    ANOTHER_MAX = 0xFF,
};

struct SomeStruct
{
    int some_int;
    float some_float;
}

class SomeClass
{
public:
    SomeClass();
    virtual ~SomeClass() {}
    virtual void Some_Virtual_Method() = 0;
    operator int() {}
    int Get_Member_Var() { return m_someMemberVar; }
    void Print_Stuff();
    static void Do_Stuff() {}
private:
    int m_someMemberVar;
    static int s_someStaticVar;
}

// We want it inlined but not in the class declaration.
inline SomeClass::Print_Stuff()
{
    for (int i = 0; i < m_someMemberVar; ++i) {
        printf("%d", i);
    }
}

// Constructor defintion for lots of members in the cpp file.
LotOMembers::LotOMembers() :
    m_member1(),
    m_member2(),
    m_member3(),
    m_memberN()
{
}
```

#### Flow Control

* Scope opening brace on the end of the line rather than a new line.
* Spaces after the control keyword and before the opening brace.
* Else follows immediately after the closing brace of the previous scope, again no new line.
* Use single line switch cases only if all cases are trivial returns or breaks, otherwise use a new line and indent for all cases.
* Cases are indented one level.
* Comment where a case fall through is intentional.
* Always include a default case in a switch.
* Be explicit about what conditional you are checking, only use '!' when checking bools and bitwise flag checks, though flag checks can also be explicit if you wish.
* You don't need to access the previous value of an increment variable in a for loop so use the pre increment operator ```++i``` not post ```i++```.
* New scopes at the same indent level should have new lines before and after them, but not at different indent levels.

```C++
void Function_With_Conditionals(const char *char_ptr, bool is_boolean, int flags)
{

    if (char_ptr == nullptr || *char_ptr == '\0') {
        return;
    }

    if (!is_boolean) {
        [...]
    }

    if (flags & FLAG_CONST_ONE) {
        [...]
    } else if ((flag & FLAG_CONST_TWO) && !(flag & FLAG_CONST_THREE)) {
        [...]
    } else {
        [...]
    }

    switch (flags) {
        case 1: // Fallthrough
        case 2:
            [...]
            break;
        case 3:
            [...]
            // Fallthrough
        case 4: {
            [...]
        }
            break;
        default:
            break;
    }

    for (int i = 0; i < 100; ++i) {
        [...]
    }

    while (*char_ptr != '\0') {
        ++char_ptr;
    }

    do {
        ++char_ptr;
    } while (*char_ptr == '\0')

    while (true) {
        while (false) {
            [...]
        }
    }
}
````

#### Operators

* Be careful when you use the increment and decrement operators, ```++i``` is not the same as ```i++``` when used as parameters or assignments. Specifically the first form (which applies to the decrement ```--i``` version too) will increment or decrement the value and then use the value as directed. The second form will use the value then increment or decrement it.
* Use the pre decrement and increment operators (```++i``` and ```--i```) when the value isn't going to be used such as in for loops or as a stand alone statement.
* All binary operators should have spaces on both sides of them.
* Don't use bit shift operators to try and optimise multiplication or division of numbers that are a power of 2. Just write what you mean and rely on the compiler doing the micro optimisation. Use bit shift when you mean bit shift.
* The remainder operator % does not work on negative numbers the way it does in some other languages. Best to cast to unsigned before using it if the value can possibly be negative or you know what it will do and expect it.
* The ternary operator should have spaces around each part of the operator.

```C++
void Some_Math_Function()
{
   int j = 0;
   bool some_very_long_named_bool;

   for (int i = 0; i < 50; ++i) {
        some_very_long_named_bool = (i % 2) != 0;
        j += some_very_long_named_bool ? 50 : 25;
        j += i + i;
   }
}

```

#### Data Variable definitions.

* Static data should generally by defined at the top of a .cpp file or the top of a function if its static data local to that function.
* Clang format can be disabled for a small block of code if you want it to be formatted a certain way with `// clang-format off` and `// clang-format on` directive comments.

#### Templates

* Prefer the use of `typename` in place of `class` for template defintions.

```C++
template <typename T>
class SomeClass
{
    // Class declaration stuff.
};
```
