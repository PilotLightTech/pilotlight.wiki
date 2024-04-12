<h2 align="center">Table of Contents</h2>

|  | | | | |
| ------------------- | ----------------------- | ------------------- | --------------- | ----------------------- |
| [General](#general) | [Variables](#variables) | [Structs](#structs) | [Enums](#enums) | [Functions](#functions) 
| [Macros](#macros)   | [Defines](#preprocessor-defines) | [Header Files](#header-files) | [C Files](#c-files) |

<h2 align="center">General</h2>

Guidelines:
1. meaningful names **shall** be used for variables, constants, and functions
2. variables shall **NOT** be declared on the same line
3. opening braces _should_ be on a new line unless the entire scope is on the same line
4. binary operators **shall** be surrounded by spaces(e.g., x = 3 + 5)
5. one space shall be left after commas
6. global variables _should_ be avoided where they are unnecessary
7. code **shall** **NOT** be split into functions unnecessarily
8. indentation _should_ use 4 spaces
9. heap allocation _should_ be minimized
10. tertiary operators **shall** **NOT** be nested
11. comments **shall** begin with "//"

<h2 align="center">Variables</h2>

Guidelines:
1. variables **shall** use meaningful names
2. variables **shall** follow the following naming convention:

```c

// scalar
int           iVariable;
uint32_t      uVariable;
uint64_t      ulVariable;
size_t        szVariable;
bool          bVaribale;

// floating point
float         fVariable;
double        dVariable;

// characters
char          cVariable;
unsigned char ucVariable;

// enums & typedefs
plSomeEnum    tVariable;
plSomeStruct  tVariable;

// pointers
int*          piVariable;
uint64_t*     pulVariable;
plSomeEnum*   ptVariable;
       // ... //
char*         pcVariable;
void*         pvVariable;

// arrays
int           aiVariable[16];
uint64_t      aulVariable[16];
plSomeEnum    atVariable[16];
      // ... //
char          acVariable[16];
void          avVariable[16];

// stretchy buffers
int*          sbiVariable;
uint64_t*     sbulVariable;
plSomeEnum*   sbtVariable;
    // ... //
char*         sbcVariable;
void*         sbvVariable;

// globals
int           giVariable;
char*         gpcVariable;
```

<h2 align="center">Structs</h2>

Guidelines:
1. struct names **shall** use camel case
2. struct names **shall** be prefixed with "pl"
3. structs _should_ always be typedef'd
4. structs when containing many members, _should_ have members be grouped into sections
5. struct member names _should_ be aligned with other members in their section
6. struct private/internal members **shall** be prefixed with an underscore and placed in the last section labeled "// [INTERNAL]"
7. public structs _should_ be forward declared
8. structure tags **shall** match the structure name with a prefixed underscore
9. structures _should_ be passed by pointer unless the structure is small

Examples:
```c

// forward declarartion
typedef struct _plPerson plPerson;

// definition
typedef struct _plPerson
{
    int         iAge;
    const char* pcName;

    // favorites & misc
    float fFavoriteFloat;
    int   iAnEvenNumber;

    // [INTERNAL]
    float _fHotness; // 0.0f...10.0f
} plPerson;

```

<h2 align="center">Enums</h2>

Guidelines:
1. enum names **shall** use camel case
2. enum names **shall** be prefixed with "pl"
3. enum names **shall** be appended with an underscore
4. enums **shall** never be used as "types" directly
5. enums **shall** be forward declared using "typedef int plSomeEnumName;"

Examples:
```c

// forward declaration
typedef int plChannelType;

// definition
enum plChannelType_
{
    PL_CHANNEL_TYPE_DEFAULT,
    PL_CHANNEL_TYPE_CONSOLE,
    PL_CHANNEL_TYPE_BUFFER
};

// variable
plChannelType tMyChanelType = PL_CHANNEL_TYPE_CONSOLE;
```

<h2 align="center">Functions</h2>

Guidelines:
1. function names **shall** use snake_case
2. function names **shall** be prefixed with "pl" 
3. private/internal functions **shall** have an additional underscore after the "pl" prefix
4. function declarations _should_ be on a single line
5. most function definitions _should_ start the function signature on a new line
6. short and simple functions _should_ be inlined and a single line
7. function input arguments **shall** appear before out arguments

Examples:
```c

// public functions (declarations)
int  pl_add_numbers(int iA, int iB);
bool pl_is_button_hovered();

// private/internal functions (declarations)
static float  pl__find_average(float fA, float fB);
static void   pl__fill_buffer (char* pcBuffer, size_t szSize);

// simple functions
static inline pl__add_numbers(int iA, int iB) { return iA > iB ? iA : iB; }

// definitions

int
pl_add_numbers(int iA, int iB)
{
    return iA + iB;
}

static float
pl__find_average(float fA, float fB)
{
    return (fA + fB) / 2.0f; 
}

```

<h2 align="center">Macros</h2>

Guidelines:
1. macros _should_ be uppercase with an underscore between words
2. macros _should_ be prefixed with "PL"
3. macro arguments **shall** be surrounded by parenthesis
4. new macros **shall** be created sparingly
5. macros used to "compile out" functions _should_ follow the function naming conventions (e.g., logging, profiling)

Examples:
```c

// Guidelines [1][2][3]
#define PL_GET_MAX(x, y) (x) > (y) ? (x) : (y)

// Guideline [5]
#define pl_initialize_profile_context(tPContext) pl__initialize_profile_context((tPContext))
```

<h2 align="center">Preprocessor Defines</h2>

Guidelines:
1. preprocessor defines **shall** be uppercase with an underscore between words
2. preprocessor defines **shall** be prefixed with "PL"

Examples:
```c
#define PL_MAX_GRENADES 1024
```

<h2 align="center">Header Files</h2>

Guidelines:
1. header file names **shall** be camel case
2. header file names _should_ be short and concise.
3. header file names **shall** be prefixed with "pl_"
4. header file names **shall** be appended with the following for platform dependent headers:
     1. "_win32" for _Windows_ specifics
     2. "_linux" for _Linux_ specifics
     3. "_macos" for _MacOs_ specifics
     4. "_vulkan" for _Vulkan_ specifics
     5. "_metal" for _Metal_ specifics
5. header files _should_ only include standard headers
6. header files _should_ be split into sections with sections denoted as:
```c
//-----------------------------------------------------------------------------
// [SECTION] my section
//-----------------------------------------------------------------------------
```
7. header files _should_ begin with the following:
```c
/*
   <header file name>, v0.1 (WIP)
       * brief description or notes
*/

/*
Index of this file:
// [SECTION] documentation
// [SECTION] includes
// [SECTION] defines
// [SECTION] forward declarations & basic types
// [SECTION] public api
// [SECTION] enums
// [SECTION] structs
*/
```

<h2 align="center">C Files</h2>

Guidelines:
1. c file names **shall** be camel case
2. c file names _should_ be short and concise.
3. c file names **shall** be prefixed with "pl_"
4. c file names **shall** be appended with the following for platform dependent c files:
     1. "_win32" for _Windows_ specifics
     2. "_linux" for _Linux_ specifics
     3. "_macos" for _MacOs_ specifics
     4. "_vulkan" for _Vulkan_ specifics
     5. "_metal" for _Metal_ specifics
5. c files _should_ be split into sections with sections denoted as:

```c
//-----------------------------------------------------------------------------
// [SECTION] my section
//-----------------------------------------------------------------------------
```

6. c files _should_ begin with the following:
```c
/*
   <c file name>, v0.1 (WIP)
       * brief description or notes
*/

/*
Index of this file:
// [SECTION] internal documentation
// [SECTION] includes
// [SECTION] defines
// [SECTION] forward declarations & basic types
// [SECTION] internal api
// [SECTION] internal structs
// [SECTION] public api implementations
// [SECTION] internal api implementation
*/
```
