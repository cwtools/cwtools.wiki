This page tries to explain a little about the design/architecture of CWTools.

# CWTools
The base library is split into a number of different namespaces, which form layers.
## CWTools.Common
This contains base types used through the library, and shouldn't really have any logic, just structures.
### Constants
Some of the key types here are:
* Effect
* IScope
* IModifier
Which are the core game-specific data types.
### <game>Constants
Contains the implementations of the interfaces above
## CWTools.Parser
This contains the main parser, its data types, and a number of other misc parsers.
### Types 
This defines the raw parse tree type.
### SharedParsers, CKParser, Printer
These contain the core PDSScript parser, with `CKParser.parseString` being the main way to call it. This parser supports all PDS games.
### DocsParser, UtilityParser, SetupLogParser
These are parsers for other PDS files such as `trigger_docs`.
### <game>Parser
These contain a few misc functions that parse some config files but are aware of their game's specific types
## CWTools.Localisation
This contains the various parsers for localisation files
### LocalisationDomain
This defines the core localisation types, crucially `ILocalisationAPI`, the standard interface for all localisation providers.
### YAMLLocalisationParser
This is the base implemention of the YAML localisation parser.
### <game>Parser
For the yml games, this is a structure that finds, parses (using the yaml parser) and restructures the localisation files. It then returns `ILocalisationAPI`
For CK2, this is a .CSV parser that also returns an `ILocalisationAPI`
