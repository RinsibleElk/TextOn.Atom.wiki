# Keywords

## \#include

\#include allows you to structure you projects into multiple files, potentially even reusing components.

The syntax is:

    #include "variables.texton"

where "variables.texton" should be a relative path to another file (you can use ../../directory/file.texton etc, but do use forward slashes, even on windows).

In effect all the lines in "variables.texton" are then inserted into your current working file.

    Note: if you \#include the same file twice, the second is ignored.

## @func

@func allows you to define a "function". These form the building blocks of the text layout.

The syntax is:

    @func @MyFuncName {
        My function contents here.
    }

Within a function, each line of raw text is considered to be a sentence for output.

There are special constructs that can be used within functions to guide how the text will end up being generated.

Every project must have a function called @main. TextOn.Atom will detect this function and that will set out the layout for the generated text.

### @seq

@seq stands for sequential. Each function is technically one of these itself. It just means that sentences will all be included in the output in order.

    @seq {
        This.
        And this.
    }

will output:

    This.  And this.

### @choice

Only one of the sentences will be included in the output. This will be decided based on a random choice.

    @choice {
        This.
        Or this.
    }

will output:

    Or this.

(with 50% probability)

### @break

This will add a paragraph break in the text.

### {|||}

Within a sentence, you can also make random choices. For example:

    Hello, {my name is|I am called|they call me} Elk.

### $VarRef

You can specify a variable substitution using the dollar syntax. The variable must be defined earlier in the script, ie before the function that it is referenced in. I'll explain how to define variables later.

### @SomeOtherFunc

You can invoke another function from within this function by writing the function's name instead of writing a sentence. The function must have been defined earlier in the script. Again, it's sort of equivalent to writing @seq {...... there, but less messy.

### [%AttValue = "Some value"]

You can filter out sentences, or whole functions/seqs/choices/etc based on the value of an attribute that was defined earlier in the script. The condition goes after the end of the construct that you want to filter.

Examples:

    I only want to see this if gender is male. [%Gender = "Male"]
    I don't want to see this if gender is male. [%Gender <> "Male"]
    @SomeFunc [%SomeAtt = "1" && %SomeOtherAtt <> "Hello"]
    @seq {
        Some text here.
    } [%Foo = "Bar"]

## @var (@free) $VarName =

To use a variable replacement in the text you need to declare it, and tell TextOn.Atom what values are allowed to be used for that variable (or @free means that any value can be used). You can also provide some information to give to the user/yourself to help them decide how to set it.

The most basic variable is:

    @var @free $MyVariable = "I am a variable."

You can also provide suggested values:

    @var @free $City =
        "Which city do you live in?"
        {
            "London"
            "Berlin"
        }

If you remove the @free keyword, the variable becomes constrained and can then _only_ take one of its suggested values.

Finally you can put conditions on suggested values. These may depend on other variables and on attributes.

    @var @free $City =
        "Which city do you live in?"
        {
            "London" [$Country = "U.K."]
            "Berlin" [$Country = "Germany" && %Purpose = "Magazine"]
        }

In later versions of TextOn, variable suggestions and constraints will be used to provide a nice experience for the user when generating texts from their scripts.

## @att %AttName

You must define an attribute before using it in conditions in the text and in variables. Attributes can only take one of a preset set of values (ie they cannot be "free" in the way that variables can be). As discussed earlier, these can be used to provide filtering on the text and on variable suggestions. You can have conditions on the values, but these may only depend on other (previously defined) attributes.

    @att %Gender
        {
            "Male"
            "Female"
            "Attack helicopter"
        }
