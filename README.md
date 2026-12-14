# Yufie

Yufie is a systems language designed to replace C in personal projects. It aims to match the performance of C11 while preventing compilation of code that would lead to undefined behavior or memory-unsafe states.

### Syntax

Yufie is not another language that simply shortens `function` to `fn` and `int` to `i` for “convenience”. It focuses on being gentle on the eyes, direct about its intentions with your machine, and cute

You won’t find special symbols in places where they aren’t needed. Every symbol that is introduced exists solely to improve readability.

### Implementation

Yufie is built around 30–50 cross-platform primitives that its compiler (puf) translates into pure C.

Interoperability with existing C libraries is supported. As the ecosystem grows, reliance on C is expected to decrease over time

A full list of primitives, parser details, and design rationale can be found in the [technical description](technical_description.md)
