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
### ConfigParser
This defines and parses the `.cwt` config file format used by cwtools to provide intelligence language analysis.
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
## Game
This contains the main language services, of type `Game`. A `Game` class uses a number of other services (usually named `Manager` to provide a number of language features. 
### GameTypes
This defines the main `IGame` interface, which consists of three tiers with more game specific knowledge.
cwtools-vscode runs through this interface.
### Game
This class coordinates a number of services to perform game analysis. Each game passes it slightly different functions, lists and types with game specific settings. When created (using `CreateGame`) it immediately loads and parses all game files. Validation is performed on demand, as are other language features.
### Todo managers
## CWTools.Validation
This is a bit of a mess.`Validation.fs` defines the basic error structure, `Rules.fs` defines the main analyzer. Other files are generally bespoke validators for other things.
### Rules
This contains five things
* `RuleApplicator`, the main rule based validator. This takes a set of rules (from .cwt files) and an entity, then uses them to traverse over the entity data structure and then returns all validation errors inside it.
* `FoldRules`, the main analyzer. This uses the same rules and algorithm as the RuleApplicator, but instead of validating is used to collect data. This can range from finding all used variables to finding the scope context at the cursor
* `CompletionService`, the completion service. This takes the rules, an entity, and a position. It finds the rules applicable in that position and returns a list of completion items
* At the top of the file are all the field functions. These have two forms, one which returns an error (for validation) and another than returns true/false (for traversing).
* At the bottom of the file are some utility functions for things like finding all defined types and enums.
### LocalisationString
This validates localisation strings (e.g. check for matching $$, that referenced keys exist, etc)
### STLLocalisationValidation.fs
Confusingly, this contains the main localisation validation used for all games.
### Compute
These are the data items that are cached per file, and differ from game to game.