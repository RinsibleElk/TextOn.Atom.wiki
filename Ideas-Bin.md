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

## General refactor

Can I separate out into core libraries and multiple executables - eg TextOn.Core.dll, TextOn.DTO.dll, TextOn.Atom.exe, TextOn.exe. The DTO one would contain reflected definitions of the stuff that the js needs, and also compiles to ensure a consistent cross domain communication.

## Batch mode

Effectively, you can run once to compile the template, and generate the format of the CSON inputs required for batch generation, then you can prepare a CSON generation file to actually do the generations, possibly farming out generated text into separate files.

## Caching on files

At the moment everything is single file really, and TextOn loads included files directly, but uses a service called a file resolver to do this. Technically, what would be better is if TextOn.Atom implemented a clever file resolver that remembers what _Atom_ thinks the current lines are for each file (ie before the user saves). It could go a step further and lint files that reference the currently edited file. Perhaps I should basically only do project based linting. Then I could see if I can figure out how to extend linter to mark dodgy files in the tree view. Someone's got to have made that extension surely? Has anyone done a cheeky linter add-on to show errors in tree view? Seems an obvious one.

## Project tree view

How about a pane with a read-only tree view of the project, and clicking on lines takes you to them?

## Stats

We could collect stats either automatically or on-demand (not sure). I think we were thinking about max, min, and typical of:
- Character count
- Word count
- Sentence count.

We can do this per function, as that is a useful intermediate result anyway.

The main question is what we do about variables and attributes when we do stats... and when and where and how does the user want to see them?

## Generate variable/attribute.

Suppose you have a syntax error and you actually do want that variable. Or you've copy-pasted some text in and it had variables in it. You could highlight a variable and do some command or something and it makes the variable for you?