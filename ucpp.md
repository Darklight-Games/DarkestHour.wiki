UCPP (`U`nreal `c`ode `p`re`p`rocessor) is an in-house tool developed to extend the capabilities of the UnrealScript syntax.

# Parameterized Strings
When building complex strings through concatenation, the syntax can become cumbersome and difficult to read. For example:

    Log("The quick brown " $ Fox $ " jumped over the lazy " $ Dog);

The new parameterized string syntax allows the user to input the concatenation value directly inside the string literal:

    Log(@"The quick brown {Fox} jumped over the lazy {Dog});

