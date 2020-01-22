### Jomini
* [ ] Completion in loc
* [ ] Completion for loc in script
### HOI4
* [ ] Better handling of vars (two forms bad errors) 
* [X] ~Strict cardinality mode~ Support `## cardinality = ~1..2` which is only a warning if below the lower bound
* [X] Fix bug with using scripted variables in int_variable_field (changeScope returns NewScope which is rejected)
* [X] Add support for HOI4 hardcoded variables (`party_popularity@<party>`)
* [ ] Extend support for HOI4 hardcoded variables (`party_popularity@enum[...]`)
* [ ] Add some sort of subtree scoped values, for temp variables indexers in `any_of` and similar. E.g. can only use values set in the same effect
* [ ] Add support for `?` default avlues
* [X] Add better handling of quotes (required/disallowed/allowed)
* [X] Add a subtree ignoring data type. e.g. ` text = ignoreall` -> `text = { blah = blah }` isn't validated. This could also be used to handle nested types
* [ ] Add hardcoded enums for each modifier categories
* [ ] Add dynamic modifier syntax in modifiers block? Or in types
* [ ] Check UTF-8 vs UTF-8 BOM encoding for different folders
* [ ] Check for characters not in HOI4 font
* [ ] Add unique type name validation
* [ ] Check for even number of quotes in localisation
* [ ] Check for space between version number and desc in loc (verify this is actually required)
* [X] Strip `?` from value_set[variable]
* [X] Drop one word loc errors (e.g. in line loc "blah") to info, and give unique code
* [X] Date can be YYYY.MM.DD.HH
* [ ] Scan for unused portaits/events/etc
* [ ] Support localisation links/arrays
* [ ] Add "exclusive" subtypes, which either don't match if anything else matches, or prevent any other subtype matching if they match `## only_if_not = { subtype_one }`
### Misc
* [ ] Fix event graph save to file
* [ ] List all unused loc
* [ ] Don't use a prefix search for vanilla exe
* [ ] Warn when a file has wrong casing in extension
* [ ] Somehow highlight which files didn't load
* [ ] Add a debug command to dump defined enums/types/etc
* [ ] Drop quotes in scope ToString()
* [ ] Formatting: support inline comments
* [ ] Rework localisation links to be defined in config
### Validation
* [ ] Check that `@` variables have been defined (and generally overhaul how they're checked instead of just OKing)
* [ ] Bump missing values down to info level if they match a saved `@` prefix (e.g. blah@ROOT and blah_TAG)
* [ ] Extend event target flow validator to variables in hoi4
* [ ] Merge identical errors (but perhaps log?)
* [ ] Replace the mixed key/key-value validator with one that errors if you have leafvalues and no leafvalue rules
* [ ] Add error on unused types (set in type)
* [ ] Shared cardinality for several rules
### Internals
* [ ] Better large file cutoff for parser
* [X] Investigate expanding the position type to increase the max line number. Take 3 bits from the height mask?
* [X] Upgrade libgit to remove libcurl requirement
### CLI
* [ ] Add param to control whether to use binary or xml cache files
* [ ] Add severity to the csv
* [ ] Add command that takes a file and formats it (or writes it formatted somewhere)
### CWTools
* [ ] Extensibility framework
### Stellaris
* [ ] Chinese support