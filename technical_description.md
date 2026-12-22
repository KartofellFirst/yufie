> [!NOTE]
> Project is still on its very early stage. <br>
> First stable release is planned in 2027. <br>
> After first alpha of the compiler is ready, later versions of it will be written in Yufie itself

# Technical description

Puf uses gcc 12+ with flags: <br>
<i>-fwrapv, <br>
-fno-strict-aliasing, <br>
-fno-delete-null-pointer-checks, <br>
-funsigned-char </i>

C code standard: C11;

Compilation layers:

`
Yufie (main.yuf) ~> puf (main.yufc) ~> gcc (main.o) ~> binary file (main)
`

<hr>

*How we define what is a primitive*:

- Even though we want to have the least amount of primitives, if something is too complicated to rewrite — there is no reason not to make it a primitive

- We also add operators that allow us to work with C libraries immaculately

- And operators that allow us not to write platform-dependent code

<hr>

Primitives:

```
math
a + b, a - b, a * b
a / b, a % b
-a

bits
a & b, a | b, a ^ b (and/or/xor)
~a (inversion)
a << n, a >> n (bitwise shift)

logic
==, !=, <, <=, >, >=, &&, ||, !

transformations
(int8_t)x (int64_t)x (int8 just for symmetry)
(uint8_t)x (uint64_t)x
(float)x (double)x
(size_t)x (maybe (uintptr_t)p)
(char)x
(T*)x  ~also written: x to refto T, or x to ref T
memcpy(&dst, &src, sizeof dst)

Memory
val = valof ptr, valof ptr = val, ptr = addr x
ptr[i], addr ptr[i]
malloc(n), free(p)
memset(ptr, byte, n)
sizeof
struct, st.field = val, age of st_ptr = val
nothing  ~null pointer

General management
label:
goto label
if (..) goto label;
if (..) {..};
function(args)
return x
exit(code)

Outside interactions:
main(argc, argv) (getting on-launch args)
#include (also maybe extern later)
fopen(pth, w/a/r), fwrite(), fclose()
printf()
fgetc()
stdin, stdout, stderr
EOF
```

In puf translation process, the main priority is to avoid UB.

### puf parser syntax:

`;` — is a symbol that defines the end of the command. We forbid to use it directly, but later we will be referencing to it anyway

Every line-break outside of branches, braces and comments will be converted into `;` <br>
`. ` everywhere except comments will be converted into `;` <br>
You can mark code snippets with `│` , `    ` (the python way, 4-spaced tab) or mix them together

Yufie has split keywords like `append .. with` that compile normally, but users cant create similar constructions

#### Comments:
```
~this is just a comment. it never ends until the line breaks
```
multi-line:
```
~> this comment contains
linebreaks
btw! <~
```

#### Import:
```
<pathread.h> :3
<string.h> :3
cutelib:3
cutemodules.module :3
```
and of course
```
<string.h>, <time.h> :3
tweaks.theme, hex, Qt :3
```

#### Logic
Conditions:
```
a is b ~if a equals b
a > b ~also works with <=/>=/<
a and b
a or b
not a
```

Set comparisons order with brackets 
```
(a and not b) or c
```

conditions return int8_t value and can be used as a part of regular expressions or assigning bool values

in long linear conditions, `or` or `and` can be replaced with `,`, depending on what stands at the end of the conditions sequence. example:
```
((workIsDone, gotHomeSafe, relaxed and (hadDinner is not true)) 
is (workIsDone and gotHomeSafe and relaxed and hadDinner is not true)) ~will return true
```

type comparisons can be done with `is like`:
```
x = 32345 as int32_t
y = 33 as int64_t
b = x is like y        ~false
d = y is like int64_t  ~true
```

Block of errors:
```
a, b              ~only 2 conditions, write `and` or `or`
a, b, c           ~no final word, so the commas mean nothing
a, b and c or d   ~mixed operators, undefined order
a and b, c        ~a comma can't come after the word, c must be an action but it isn't
```

#### Statically typed variables
are assigned with `as` operator
```
X as float
Y as double
V as int64_t
F as uint64_t
S as char
B as bool

~> 
with manual type definition you can also do int32_t or other types and they will also work 
int8_t and uint8_t are equaled to just int and uint
<~
```
and auto:
```
X = 0.0f
Y = 0.0
V = -0 ~can be - or +
F = 0
S = «0» ~or ‘0’/`0`
B = false
```
Or combine them
```
X = -4 as int32_t
```

#### Structures
Structure is a special type made of other types. It is declared with `set .. as` operator
```
set cat as { age as int, name as string }
```
you can create variables of that type with `as .. is`
```
kitty as cat is { 1, “kitty” }
```
or `..’s <field> =`
```
kitty’s age = 1
```
Then read values with `of`:
```
max (age of kitty) (age of other_kitty)
```

In general, `... of ..` and `..'s ...` are equaled, so
```
age of kitty = 1      ~assign
kitty’s age = 1       ~assign
if age of kitty is 1  ~compare
if kitty’s age is 1   ~compare
```
are the same

#### Functions
You can define a function with
```asciiart
myfunc
returns x
│ do_stuff
│ x = calc_c
```
Add arguments wrapped in braces
```asciiart
max (val1 val2) returns bigger
│ if val1 > val2, bigger = val1, 
│ else bigger = val2
```
Function auto-returns at the end or when you call `interrupt function_name` inside of it:
```asciiart
max (val1 val2) returns bigger
│ if val1 > val2,
│ │ bigger = val1
│ │ interrupt max
│ bigger = val2
```
Every argument is optional. If you call `max 5` it will receive `val1=5 val2=“\0”` empty string 

Calls:
```
do_stuff  ~function without arguments
~> when arguments are simple, just write them <~
print “4”
max x 0
~> for separation you can use () <~
print “%d” (max 4 5)
```

#### Pointers

```
refto T      ~pointer to type (also just `ref T`)
addr x       ~address of x
valof x      ~read through pointer
valof x = v  ~write through pointer
nothing      ~null
p[i]         ~indexing stays
```

Fields through a pointer dereference automatically. Means that `age of p` or `p's age` are the same as `age of (valof p)`

#### Branching
Classic `if (condition) {} else {}`
```asciiart
if is_true,
do_when_true
do_after_that,
else
│ do_when_not_true

if is_bad,
│ get_it
│ hop_off
```
consider that `, else` can be placed anywhere or not placed at all. Everything between `if .. , ` and `, else` will be turned into branch even when `│` is not set

Conditional goto (`if (condition), goto label`) always takes exactly one line, so they have a separate style of use
```
true_label if a > b, else false_label
```

#### Arrays and strings
All arrays in yufie are fixed-type. even arrays of arrays must all be one type. Copy with it

Declaration:
```
x = [] as int  ~empty ones
x = [0., 3., 7.]  ~auto-typed. and yes, “,” is not “and” inside of [] 
x = [[1.3f, 4.0f], [0.0f]]  ~arrays of arrays
x = “bububububebebbe”  ~arrays of chars
x = [{1, “kitty”}] as cat  ~arrays of structures
```

methods:
```
lenof x
b = x[0] 
x[3] = c
```

`append .. with` creates a new array and leaves the old one unchanged:

```
y = append x with [a]    ~x is untouched; y is x plus [a]
```

#### Labels
You can give names to your code snippets
```yuf
print_swiff:
print “swiiff”
x = append x with “sw”
```
calls
```
print_swiff ~simple
print_swiff if true ~conditional
print_swiff if false, else terminate ~terminate is a label too
```

#### Transformations
Transformations are done with  `to`  operator
```
x = y to int  ~remember that int is a shortening for int8_t
```

#### Compiler operations
**Repeaters:**
Repeaters allow to make pseudo cycles, where steps count is a multiplier
```
:> here_is +0 literally_any_code <:
* 5
```
and environment dependent code. For example:
```
:> exit 1 <: * get_shell_name is “zsh”
```
repeaters cannot contain more than 1 line of code. `:> \n <:` will cause an error when parsing. Instead we recommend putting functions in there:
```
:> myfunc 5 11 true <: * 14
```
repeater without multiplier will not be executed, so can be used as another “risky” type of comments: `:> hello :3 <: x = 0`
