This article attempts to explain the various usage of this library by `cwtools-vscode`, the main consuming application. `cwtools-vscode` uses the `cwtools` library as a Language Server, and to implement https://microsoft.github.io/language-server-protocol/ . In order to do this a lot of the features of `cwtools` are based around providing the features required by that spec (validation, completion, hover, etc). However, the library can be used for more general analysis, in a similar way to most compiler services.

## `Game`, the starting point

