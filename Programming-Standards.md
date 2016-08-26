![](http://imgs.xkcd.com/comics/code_quality.png)

# Spaces vs. Tabs #

"Soft tabs" consisting of `4` spaces should be used instead of a hard tab character.

The reason for this is that different programs and platforms handle and display tabs differently, meaning a space is always a space, but a tab is not always a tab!

# Braces #

Braces should always appear around any scope change, with each brace being on a separate line.

```
if (Foo())
{
    for (i = 0; i < 10; ++i)
    {
        Bar();
    }
}
else
{
    i = Goo();

    switch(i)
    {
        case 0:
            Car();
            break;
        default:
            break;
    }
}

```

> **NOTE:** `switch` `case`s do not need separate bracing since separate cases don't generate nested scopes.

# Naming #

Consistent naming of variables, classes and functions is incredibly important.

Borrowing from existing standards, **all** names must employ [CamelCase](https://en.wikipedia.org/wiki/CamelCase) for consistency.

## Classes ##

All Darkest Hour: Europe '44-'45 classes must be prefixed with `DH`.  For example:


```
class DHPlayerReplicationInfo
```

Underscores (`_`) should **not** be used.


## `bool` variables and functions ##

All `bool` variable and function names should be in the form of a question.  Rather than:

```
bDirty
bCleanRoom
Protected()
```

we use:

```
bIsDirty
bShouldCleanRoom
IsProtected()
```

Additionally, there exists a convention in UnrealScript to prefix all `bool` **variables** with a `b` character (eg. `bIsFoobar`).  While I *personally* dislike the practice, there are already mountains of code in use that adheres to this convention; we therefore adopt it as a de-facto standard.

## Keywords ##

All [UnrealScript keywords](http://www.unrealtexture.com/Unreal/Downloads/3DEditing/UnrealEd/Tutorials/unrealwiki-offline/unrealscript-keywords.html) such as `if`, `for`, `string`, `quat`, `none` etc. should be lower case so they are differentiated from named symbols.

# Legacy Code #

There is a ton of *terrible*, *awful*, *nasty*, *despicable*, *dirty*, *wretched* pre-existing code in Darkest Hour and Red Orchestra, there's no question about it.  However, for the most part that code *works*, which means we should treat it carefully and with a certain level of begrudging respect.

Re-factoring is encouraged, but *only* when the changes are within the scope of code that is already being rigorously tested. Major re-factoring simply for the sake of doing so is *highly* discouraged, as it has a high likelihood of creating knock-on bugs that may get into a live build without ever having been identified.

# Headers #

All official Darkest Hour: Europe '44-'45 `*.uc` files should contain the following header:

```
//==============================================================================
// Darkest Hour: Europe '44-'45
// Darklight Games (c) 2008-2016
//==============================================================================
```

# Comments #

Ideally, code you write should be [self-documenting](http://en.wikipedia.org/wiki/Self-documenting), however in practice comments are needed to aid the maintainer in understanding the implementation and design of code.