# Goals

 * As fast as possible (10x faster math and callbacks relative to ChaiScript)
 * Simple to use (>= 1/2 as magical as ChaiScript)
 * Compile-time `constexpr` capable, which probably means header only. Header only is not a goal, it would just be a consequence.
 * Designed for C++20
 * Resumable functions / generators designed from the beginning (but not necessarily implemented in the beginning)
 * Simple start

# Requirements

 * No exceptions
 * No Allocations
 * All globals are `const`
 * All functions are pure, they can reference globals, but they must be known ahead of time (See "all globals are const")
 * Any function can be parse-time evaluated if all input values are known at parse-time
 * C++ functions can also be marked `pure` at registration time, for parse-time evaluation

# Choices

 * No implicit conversions possible
 * No unsafe or data-losing comparisons or operations
 * No type-based overloads allowed inside of script
 * Arity-based overloads allowed inside of script
 * Type-based and arity-based overloads allowed for exposed C++ functions, but the set is not dynamic. It must be provided at compile-time

# Questions

 * Are script functions allowed to overload C++ functions? They will take lowest priority since they have no type information
 * Can C++ functions be allowed to take anything, generic like the script functions?
 * Is type-checking allowed inside of script?
 * Should we allow code outside of functions? Global code? I think not, this was always a pain to distinguish between function code in ChaiScript.

# Basics

## Process

Tokenizer -> AST -> High Level Execution Engine Output -> Evaluate as many pure functions as possible, looping to find more opportunities -> Optimize High Level Execution Engine Code for what's remaining at runtime

## Language Syntax and Features

Everything is explicitly `auto`, and no assignment = for initialization

```
auto add(auto x, auto y) {
  return x + y;
}
```

```
auto fancy_math(auto x, auto y, auto z) {
  auto mult{x * y * z};
  return mult + x + y + z;
}
```

Initially only `return`, `while`, and `if` will be supported for control flow

```
auto things(auto input) {
  if (input > 5) {
    return input * 3;
  } else {
    auto i = 0;
    auto total = 0;
    while (i < 100) {
      total += (i++);
    }
    return total;
}
```

Questions

 * are values const by default?
 * reference vs value semantics?
