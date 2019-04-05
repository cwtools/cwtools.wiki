This page tries to explain a little about the design/architecture of CWTools.

# CWTools
The base library is split into a number of different namespaces, which form layers.
These layers are roughly:
* Common: Core types
* Parser: PDSScript files parser and printer (parsetree)
* Localisation: PDS games localisation parser
* Process/Process: PDSScript semantic processing, editable structures (AST)
* Process/Scopes: Abstraction/analysing of scope context and change
* Validation: Validators that run over the AST
* Game: A unified service that loads the entire game/mod and provides language features

## CWTools.Common
This contains base types used through the library, and shouldn't really have any logic, just structures.
### Constants
Some of the key types here are:
* Effect
* IScope
* IModifier
Which are the core game-specific data types.
### [game]Constants
Contains the implementations of the interfaces above
## CWTools.Parser
This contains the main parser, its data types, and a number of other misc parsers.
### Types 
This defines the raw parse tree type.
### SharedParsers, CKParser, Printer
These contain the core PDSScript parser, with `CKParser.parseString` being the main way to call it. This parser supports all PDS games. The printer provides a way to output the parse tree back to text.
### DocsParser, UtilityParser, SetupLogParser
These are parsers for other PDS files such as `trigger_docs`.
### [game]Parser
These contain a few misc functions that parse some config files but are aware of their game's specific types
## CWTools.Localisation
This contains the various parsers for localisation files
### LocalisationDomain
This defines the core localisation types, crucially `ILocalisationAPI`, the standard interface for all localisation providers.
### YAMLLocalisationParser
This is the base implemention of the YAML localisation parser.
### [game]Parser
For the yml games, this is a structure that finds, parses (using the yaml parser) and restructures the localisation files. It then returns `ILocalisationAPI`
For CK2, this is a .CSV parser that also returns an `ILocalisationAPI`
## CWTools.Process
This namespace contains all the middleware processing for game script.
### Process
This defines the AST. It's a tree where `Child` is the main type for each element. This AST is mutable, and can be printed back to the parse tree using `ToRaw`.
`BaseProcess` contains the logic that converts the parse tree to the AST.
Some key notes:
* Strings are interned using `StringResource.stringManager`
* Positions are stored using the `range` type extracted from the FSharp Compiler (which interns paths and is very compact)
### Scopes
This contains the logic for handling Scope changes. `ScopeContext` is the state at any point in time, and `createChangeScope` returns a function that takes a key, the current scope and tries to change scope. The Results of this are `ScopeResult` and range from returning the new Scope (and context) to returning an error to returning that a variable was found.
There's also a version of this adapted for localisation scope changes
### [game]Scopes
These contain the default values for various sets of scope links/triggers/effects per game.

