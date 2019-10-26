### Initial setup
1. Install [VS Code](https://code.visualstudio.com/), or make sure it's up to date
2. Install the (CWTools extension](https://marketplace.visualstudio.com/items?itemName=tboby.cwtools-vscode).
3. Recommended: Enable auto-updating extensions from the menu in the Extension panel
4. Clone the rules for the game (or download) them into specific folder (e.g. C:\Users\Thomas\Git\cwtools-custom-config)

### Game setup/config
1. Open VS Code, and open the `game` folder from "Open Folder"
2. Open the settings for this workspace. "File", "Preferences", "Settings", then click the "Workspace" tab in the window that opens
3. Set the following settings under "Extensions", "CWTools configuration":
4. 1. Enable `cwtools.errors.vanilla`, e.g. `"cwtools.errors.vanilla": "false"`
   2. Set `cwtools.rules_folder` to the rules folder, e.g. `"cwtools.rules_folder": "C:\\Users\\Thomas\\Git\\cwtools-titus-config\\config"`
   3. Set `cwtools.rules_version` to `manual`, e.g. `"cwtools.rules_version": "manual"`
   4. Set `cwtools.trace.server` to "messages" (for easier debugging), e.g. `"cwtools.trace.server": "messages"`

### Usage
1. Open VS Code, and open the `game` folder from "Open Folder"
2. Open a `.txt` file
3. In the bottom right of the screen, click the "Plain text" label and swap the language to "paradox"
4. Wait for the extension to load, you can see the progress in the bottom left (Loading projects..., Validating files...)
5. Enjoy! If you see any problems with the rules, make sure the send the writers' feedback.