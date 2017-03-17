UCPP (`u`nreal `c`ode `p`re`p`rocessor) is an in-house tool developed to extend the capabilities of the UnrealScript syntax.

# Parameterized Strings
When building complex strings through concatenation, the syntax can become cumbersome and difficult to read. The new parameterized string syntax allows the user to input the concatenation value directly inside the string literal. For example:

    Log(@"The quick brown {Fox} jumped over the lazy {Dog});

The compiler will expand the above line to:

    Log("The quick brown " $ Fox $ " jumped over the lazy " $ Dog);