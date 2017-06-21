## Tooltips

We probably want these but what should they contain?

- variables and attributes - could just show a nicely formatted definition.
- function - I was wondering about setting up attributes and variables with default values and running the generator 
  - in fact we could do this for any definition line - not clear if that would be unbearable though

## Autocomplete

Atom provides some autocomplete functionality out of the box, but we could supplement it a bit based on context.

- A bit of playing proves that this is fairly gash out of the box, so it's a definite must have, particularly for multi-file stuff.

## Go to definition

With a keybinding (and possibly a context menu? is that a thing here?) we could go to definition of variables, attributes and functions.

## Snippets

Are there any snippets we could give that might be useful? Not sure if this would be useful at all, given users can very easily do common refactors like cut and paste some code into a new function or wrap code into choice blocks and so on?

## Generation

This is the important bit. We'd want a new Pane, that has some uber clever Javascript in it that can make a dynamic form to fill in, and then produces generated text below, with links back to the original project lines that generated each line of text. Loads to think of here, and this is by far most difficult feature, but a crucial one I think.

One possibility is we have four panes that interact as follows:

### Attributes Pane

For each attribute defined in the current open script, in order, we have drop down menus allowing the user to select a value. We could have colorizations recoloring filtered-out lines in the text to grey. There would be a reset button, but otherwise once you've selected a value, you move on to the next attribute.

### Variables Pane

Similar to the Attributes Pane, but with variables, and free variables would be represented with combo boxes or text boxes as appropriate. Once you've finished defining the variables, a Generate button appears...

### Output Pane

Generated text is output in this pane. Somehow (Alt?) we allow users to click back to the line in the script that led to the generation of that sentence.

### Stats Pane

Updates with statistics for generation based on the settings in each of the three other panes. For example:

| | Max | Min | Ave | Current |
|:-:|:-:|:-:|:-:|:-:|
| Characters | 1016 | 952 | 979 | 986 |
| Words | 242 | 201 | 212 | 216 |
| Sentences | 26 | 22 | 24 | 24 |

## General refactor

Can I separate out into core libraries and multiple executables - eg TextOn.Core.dll, TextOn.DTO.dll, TextOn.Atom.exe, TextOn.exe. The DTO one would contain reflected definitions of the stuff that the js needs, and also compiles to ensure a consistent cross domain communication.

## Batch mode

Effectively, you can run once to compile the template, and generate the format of the CSON inputs required for batch generation, then you can prepare a CSON generation file to actually do the generations, possibly farming out generated text into separate files.

## Caching on files

At the moment everything is single file really, and TextOn loads included files directly, but uses a service called a file resolver to do this. Technically, what would be better is if TextOn.Atom implemented a clever file resolver that remembers what *Atom* thinks the current lines are for each file (ie before the user saves). It could go a step further and lint files that reference the currently edited file. Perhaps I should basically only do project based linting. Then I could see if I can figure out how to extend linter to mark dodgy files in the tree view. Someone's got to have made that extension surely? Has anyone done a cheeky linter add-on to show errors in tree view? Seems an obvious one.

## Project tree view

How about a pane with a read-only tree view of the project, and clicking on lines takes you to them?

## Stats

We could collect stats either automatically or on-demand (not sure). I think we were thinking about max, min, and typical of:
- Character count
- Word count
- Sentence count.

We can do this per function, as that is a useful intermediate result anyway.

The main question is what we do about variables and attributes when we do stats... and when and where and how does the user want to see them?

## Generate variable/attribute

Suppose you have a syntax error and you actually do want that variable. Or you've copy-pasted some text in and it had variables in it. You could highlight a variable and do some command or something and it makes the variable for you?

## Extra Colorizations for {||}

I could shade any raw text inside a {||} a bit grey? Might this make it a bit clearer that this is doing something? Can I do this in the grammar only? Suspect not...

## Document Browser

Can we provide the user with a slightly more user-friendly, read-only view into their project to help them browse through it and see what they've done so far?

### Ideas

- Collapsible tree in a panel on the right - this would be ever-present (whenever you've enabled it and are editing a TextOn document.

- It would update automatically when you switch file or as you type.
- Every element would be a link back into the main script(s).
- It would maintain a cache trying to remember your preferences for which elements should be expanded (per file) and try to guess what you mean when you add new items (non-easy but I guess it might work).
- (?) Eventually, stats could be generated on the fly and output as a little 3 line summary at the bottom - this might play nicely if we choose to implement attribute filters on the browser view, so that e.g. it only displays the stuff you've filtered in, and maybe does the variable replacements if specified and so on. You could specify a set of attributes and then check the stats and edit if the stats don't look too good.
- (?) Tool tip on hover over of a line to show what attribute filter, if any, is applied to the element.

### Issues

- What do we show for Choice/Sequential?

For example, we could show it like this, but then when collapsed things are not too clear:

    > Choice
    v Choice
        > First sentence.
        > Second sentence.
    > Sequential

- How do we show the effect that attributes have?

  - Main idea is we could have the form at the top as before, but this time, we default to having blank (no filter) in all the values. As you fill out the form, it actually filters the tree.

- How do we show the effect that variables have?

  - Don't bother?

  - Allow users to fill those in too and do the replacement?

- How do we deal with syntax errors?

  - Temporarily render the tree read-only, while the user uses the regular linter features to fix their shit?

  - Temporarily switch out the panel contents for a list of links to the errors, to help the user cycle through and fix up? (Not a fan of this - duplicates linter functionality [poorly], and probably feels horrendous.)

  - Do nothing, but updates to broken scripts won't update the tree, so it'll get stale. Some of the links will stop working effectively. (This is approximately the behaviour of the Generator pane.)

- How do we cope when the panel is not wide enough to show the contents of the sentence (probably very common)? Bit difficult to illustrate in markdown but here's a possibility, just using .. for truncation. Or we could just add a horizontal scrollbar?

    | |
    |:--|
    | v Choice                 |
    |   So you live in $City.. |
    |   Hi $City-dweller, ho.. |
    | > Choice                 |

## Private Functions

Ability to specify some functions as "private".

A private function would only be visible and referable from within the same file. 

Functionality:
- Users would not be able to "generate" these functions. (Helpful error dialog if they try?)
- They would not show up on the browser?
- Should they be "inlined" into the compilation tree? (This would mean that when browsing you wouldn't see the names of the functions you'd just see the sequence that it maps to.)
- Private functions should be local to the source file in which they are found.

## Extend variables and attributes in other files.

Idea would be if there's a library of useful variables and attributes, you could extend the variable or attribute to add new suggestions.

Example syntax:

```
file1.texton:
    @var $Country = "Which country?" {
        "Canada"
        "Japan"
    }
file2.texton:
    #include "file1.texton"
    @var @extend $Country {
        "Papua New Guinea"
    }
```

Just an idea. Not sure yet... Perhaps wait until there's concrete need for something of this nature.