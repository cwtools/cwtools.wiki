This article attempts to explain the various usage of this library by `cwtools-vscode`, the main consuming application. `cwtools-vscode` uses the `cwtools` library as a Language Server, and to implement https://microsoft.github.io/language-server-protocol/ . In order to do this a lot of the features of `cwtools` are based around providing the features required by that spec (validation, completion, hover, etc). However, the library can be used for more general analysis, in a similar way to most compiler services.

## `Game`, the starting point

`cwtools-vscode` interacts with `cwtools` through the `CWTools.Games.IGame` interface. This interface provides methods like:
```    abstract ValidationErrors : unit -> CWError list
    abstract LocalisationErrors : bool * bool -> CWError list
    abstract Complete : pos -> string -> string -> CompletionResponse list
    abstract GoToType : pos -> string -> string -> range option
```

To get hold of the interface, you use one of the game specific classes that implement it, such as `CWTools.Games.Stellaris.STLGame` and `CWTools.Games.Custom.CustomGame`. These factories all take the same setup settings `CWTools.Games.GameSetupSettings` and configure an internal instance of `CWTools.Games.GameObject` with the game specific customization.