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

4. CWTools implements the [Language server protocol](https://langserver.org/). Have a look at the spec and try out the different features:
    1.(Diagnostics)[https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_publishDiagnostics]: Try generating errors by mangling syntax, changing 
    