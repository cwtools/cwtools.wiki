This is just some notes on all the features in cwtools, to work out what could be added into an API.

# "Dumb" features (don't need rules)
## Parsers
* Simple pdxscript parser -> List of 1. Comments 2. Key = value 3. Value
* Advanced pdxscript parser -> List of 1. Comments 2. Key = value 3. Key = { ... } 4. Value with helper functions
* Parsers for things like setup.log, trigger_docs, data_types.log, jomini log files
* Localisation parsers (.yml and .csv)

## Script files
* Generic data structure for pdxscript, allowing searching and manipulating
* Helpers for searching through the data structure
* Pretty printer (e.g. load file, make changes, write back to disk)

# "Smart" features (rely on rules)
## 