Vague redesign ideas.

Instead of having a preprocessor type of idea, with #include, we could go a different way. Each file represents a compilation unit with exports and imports.

## Language changes

We deprecate #include and replace its sort of functionality with @import.

## Concepts

We start out with the tokenize, categorizer, and parser similar to now, although we leave out the preprocessor and instead maintain a set of locations where we can look for imported attributes, variables, and functions. We can then compile this in itself to get something like this:

```
    type CompilationUnit = {
        File : string
        Module : string // this will be used in the browser to prefix private function names
        ExportedAttributes : CompiledAttributeDefinition[]
        ExportedVariables : CompiledVariableDefinition[]
        PrivateFunctions : CompiledFunctionDefinition[]
        ExportedFunctions : CompiledFunctionDefinition[]
        RequiredAttributes : string[]
        RequiredVariables : string[]
        RequiredFunctions : string[]
    }
```
