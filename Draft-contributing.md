Thanks for considering contributing to cwtools! Depending on your familiarity with Paradox modding, cwtools and F#, you might want to take different approaches to getting started. This guide is intended to suggest what those routes might be.

1. Are you familiar with the cwtools extension for VS Code?
    1. Yes: Skip to 4
    2. No: I'd recommend you give it a try, install it from [here](https://marketplace.visualstudio.com/items?itemName=tboby.cwtools-vscode) then continue to 2
2. Are you familiar with Paradox modding?
    1. Yes: Following the instructions on the extension page to point this at your mod, have a play, then continue to 4
    2. No: Continue to 3
3. Do you own a copy of a modern Paradox game (EU4, Stellaris, CK2, HOI4, Imperator)? Try downloading the suggested mod:
    1. HOI4: https://github.com/EaW-Team/equestria_dev
    2. Stellaris: https://github.com/MoreEventsMod/More_Events_Mod_Beta
    
Then place the mod in your user mod folder: `C:\Users\<your_username>\Documents\Paradox Interactive\<game name>\mod\<mod folder>`
    Open VS Code, open that mod folder, then open a `.txt` file (I recommend an "event" file in the "events" folder).

4. CWTools implements the [Language server protocol](https://langserver.org/). Have a look at the spec and try out the different features (event files are a good place to experiment). I link to the specification, but VS Code provides a useful visual guide [here](https://code.visualstudio.com/api/language-extensions/programmatic-language-features#language-features-listing).
    1. [Diagnostics](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_publishDiagnostics): Try generating errors by mangling syntax, changing LHS keys randomly, or changing RHS values to be out of range.
    2. [Completion](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_completion): Trigger completion using `ctrl-space`. See how it is limited to context relevant values, and sorted roughly by usage.
    3. [Hover](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_hover): Hover over a few random elements. `country_event` or similar should show you the related localisation keys. `is_neighbour_of` or similar triggers should show you usage information as well as some context.
    4. [Go to definition](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_typeDefinition): Find a line like `country_event = { id = my_event.5 }` and press F12 on `my_event.5`. See how it takes you to the definition
    5. [Outline](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentSymbol): Open the explorer panel on the left and view the "Outline" section to see defined symbols in this document.
    6. [Actions](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_codeAction): Change the RHS value of a `title`, `description` or `name` field so that you get a `CW100` missing localisation error. Click in the error text and see the "lightbulb" appear. Select a "generate localisation .yml" option in that menu.
    
5. Get familiar with F#
If you're familiar with C#/.NET: F# is just another language that uses the same libraries and is completely compatible.
If you're familiar with Haskell/ML/etc: F# is an impure and more pragmatic functional language (sometimes mutable state is really handy for performance).
For others: It's just another programming language :)
Resources:
    1. An excellent resource for non-functional programmers: https://fsharpforfunandprofit.com/
    2. A wikibook, it's pretty good for some small examples, but not complete: https://en.wikibooks.org/wiki/F_Sharp_Programming
    3. The official docs are good: https://docs.microsoft.com/en-us/dotnet/fsharp/language-reference/
    4. A lot deeper, but the closest to official standards for design: https://fsharp.org/specs/component-design-guidelines/
    5. If you prefer a video: It's not enough itself but gives you an idea about similarities and differences between C# and F#. https://www.youtube.com/watch?v=KPa8Yw_Navk

