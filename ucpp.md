UCPP (`u`nreal `c`ode `p`re`p`rocessor) is an in-house tool developed to extend the capabilities of the UnrealScript syntax.

# Inline String Expansion
When building complex strings through concatenation, the syntax can become cumbersome and difficult to read.

The new inline string expansion syntax allows the user to input the concatenation value directly inside the string literal. For example:

    @"The quick brown {Fox} jumped over the lazy {Dog}"

The compiler will expand the above line to:

    "The quick brown " $ Fox $ " jumped over the lazy " $ Dog

# Constructors & Object Instantiation
`Object` types in UnrealScript do not have a `PostBeginPlay` equivalent that acts as the object's constructor. As a result, the language has an outmoded C-like syntax for `Object` instantiation, where the "memory" is allocated (eg. `new class'ObjectClass'`) and then some sort of "setup" function might need to explicitly be called on the object.

The new `constructor` syntax allows the specification of a function that will be run when the special instantiation logic is expressed.

### Constructor Syntax

    class Foo extends Object;

    var string Bar;

    constructor Foo(string Bar)
    {
        self.Bar = Bar;
    }

The compiler expands this to:

    class Foo extends Object;

    var string Bar;

    function Foo __ctor__(string Bar)
    {
        self.Bar = Bar;
        return self;
    }

### Instantiation Syntax
The instantiation syntax differs from the native object instantiation (ie. `new class'Foo'`) syntax slightly.

    new Foo("Okay");

The compiler expands this to:

    (new class'Foo').__ctor__("Okay");