## Prerequisites

- Atom
- Mono
- TextOn.Atom (during development Oliver/Jonas will provide binaries to users directly and a directory with the package)
- Make sure you have the Node.js package manager (npm) installed.
- Make sure you have the Atom package manager (apm) installed. This can be done using "Window: Install Shell Commands" from within the UI.
- fuzzaldrin (npm install fuzzaldrin)
- etch (npm install etch)
- request (npm install request@2.79.0)
--- the specific version here is because i think there's a bug in 2.80.0 but i don't know...
- request-promise (npm install request-promise)
- linter (apm install linter)

## Setup

- Get the above dependencies all sorted
- Either copy the package directory directly to .atom/packages/texton or create a symbolic link to where you put the package
- Put the binaries somewhere on your local hard drive - remember this location say /Users/Blah/Documents/TextOn.Atom/bin
- Open a Terminal and run 'which mono' - remember this location say /usr/bin/mono
- In Atom, open TextOn:Settings and configure the MonoPath (/usr/bin) and the TextOnPath (/Users/Blah/Documents/TextOn.Atom/bin)
- Run Window:Reload
- Make a new project directory somewhere where you want to write scripts, and make sure your files are called XXX.texton.

## Running

- Now Atom should provide a reasonable environment to edit scripts in (there are more features to come - see Ideas Bin).
- You can run the generator in a command line environment for now.
  - Windows: .\TextOn.Atom.exe --template d:\Projects\TextOn\scripts\script.texton
  - Mac: mono TextOn.Atom.exe --template /Users/username/Projects/TextOn/scripts/script.texton
- You can see the other options available by running with "--help". You can ignore the Server mode for now (this is used to provide services to Atom, it's not useful for humans).

## Recommended Atom packages

- minimap (useful for seeing your current document)
- minimap-linter (shows error linting in the minimap)
- navigate (useful for navigating around #includes)
- multi-cursor (might be just a me thing - hold Alt down and you can indent multiple lines at once)

## Other Atom tips

- Highlight a bunch of text (multi line if you want) and then type just the '{' character. You'll see you just wrapped that whole block in the {} brackets that are an important construct in the TextOn language. Then you can write @seq/@choice in front, use multi-cursor to fix the indentation etc, voila. Useful for quick editing when you realised you need to make wholesale changes to the current template.