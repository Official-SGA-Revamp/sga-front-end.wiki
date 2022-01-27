# Typescript Style Guidelines
 
Please follow Google Typescript Style Guidelines: 
* https://google.github.io/styleguide/tsguide.html.

## TL;DR
```
Style                Category
-----                ---------
UpperCamelCase	     class / interface / type / enum / decorator / type parameters
lowerCamelCase	     variable / parameter / function / method / property / module alias
CONSTANT_CASE	     global constant values, including enum values
#ident	             private identifiers are never used.
```
### Identifiers

* Abbreviations: Treat abbreviations like acronyms in names as whole words, i.e. use loadHttpUrl, not loadHTTPURL, unless required by a platform name (e.g. XMLHttpRequest).

* Dollar sign: Identifiers should not generally use $, except when aligning with naming conventions for third party frameworks. See below for more on using $ with Observable values.

* Type parameters: Type parameters, like in Array<T>, may use a single upper case character (T) or UpperCamelCase.

* Test names: Test method names in Closure testSuites and similar xUnit-style test frameworks may be structured with _ separators, e.g. testX_whenY_doesZ().

* _ prefix/suffix: Identifiers must not use _ as a prefix or suffix.

__This also means that _ must not be used as an identifier by itself (e.g. to indicate a parameter is unused).__

### Imports

Module namespace imports are lowerCamelCase while files are snake_case, which means that imports correctly will not match in casing style, such as

Some libraries might commonly use a namespace import prefix that violates this naming scheme, but overbearingly common open source use makes the violating style more readable. The only libraries that currently fall under this exception are:

* jquery, using the $ prefix
* threejs, using the THREE prefix

### Constants

CONSTANT_CASE indicates that a value is intended to not be changed, and may be used for values that can technically be modified (i.e. values that are not deeply frozen) to indicate to users that they must not be modified try using `readonly`:
```
class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;

  bar() {
    return 2 * Foo.MY_SPECIAL_NUMBER;
  }
}
```

If a value can be instantiated more than once over the lifetime of the program, or if users mutate it in any way, it must use lowerCamelCase.

If a value is an arrow function that implements an interface, then it can be declared lowerCamelCase.* 

### Naming Style
TypeScript expresses information in types, so names should not be decorated with information that is included in the type. (See also Testing Blog for more about what not to include.)

Some concrete examples of this rule:

Do not use trailing or leading underscores for private properties or methods.
Do not use the opt_ prefix for optional parameters.
For accessors, see accessor rules below.
Do not mark interfaces specially (IMyInterface or MyFooInterface) unless it's idiomatic in its environment. When introducing an interface for a class, give it a name that expresses why the interface exists in the first place (e.g. class TodoItem and interface TodoItemStorage if the interface expresses the format used for storage/serialization in JSON).
Suffixing Observables with $ is a common external convention and can help resolve confusion regarding observable values vs concrete values. Judgement on whether this is a useful convention is left up to individual teams, but should be consistent within projects.

### Descriptive Names

Names must be descriptive and clear to a new reader. Do not use abbreviations that are ambiguous or unfamiliar to readers outside your project, and do not abbreviate by deleting letters within a word.

__Exception__: Variables that are in scope for 10 lines or fewer, including arguments that are not part of an exported API, may use short (e.g. single letter) variable names.