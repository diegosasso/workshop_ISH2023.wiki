# Install the Phenoscript VS Code extension


The Phenoscript VS Code extension provides syntax highlighting and snippets for writing Phenoscript descriptions. Here's how to install it.

1. Open [VS Code](https://code.visualstudio.com/) and click on the Extensions icon in the left-hand sidebar (or press Ctrl+Shift+X on Windows or Cmd+Shift+X on Mac).
2. In the search bar at the top of the Extensions panel, type in the extension name 'Phenoscript'.
3. Select the 'Phenoscript' extension from the search results.
4. Click the "Install" button on the extension's page.
5. Wait for the installation to complete. This may take a few moments.
6. After the installation is complete, the extension will be enabled in VS Code and you can start using it. Restarting VS Code may be necessary.

# Configure Additional Handy Features for Phenoscript.

A few handy features are available in VS Code that should be set up manually. They will make using Phenoscript more convenient.



## 1. Disable Word-Based Suggestions in VScode.

By default, VS Code displays any text you have ever entered in your file as snippets in the auto-complete menu. It would be much better to disable this option for Phenoscript `.phs` files. Here is how to do it.

1. Open VS Code and press the Ctrl+Shift+P shortcut (or Cmd+Shift+P on macOS) to access the Command Palette. 
2. In the Command Palette's search bar type “settings.json” and from the drop-down menu select "Open User Settings JSON". It will open a settings.json file that looks like this:


```json
{

"security.workspace.trust.untrustedFiles": "open",

"settingsSync.ignoredSettings": []
}
```

3. Add `"[phs]": {"editor.wordBasedSuggestions": false },` to the file, so it looks like:

```json
{

"security.workspace.trust.untrustedFiles": "open",

"[phs]": {"editor.wordBasedSuggestions": false },

"settingsSync.ignoredSettings": []
}

```

4. Save the settings.json file and restart VS Code. Done!


## 2. Highlight All Occurrences of Selected Words

This handy feature allows you to quickly find the same words and subwords in the text.

1. Navigate to VS Code Extensions, type in [highlight-icemode extension](https://marketplace.visualstudio.com/items?itemName=iceliu.highlight-icemode) in the search bar and install it.
2. Open VS Code and press the Ctrl+Shift+P shortcut (or “Cmd+Shift+P on macOS) to access the Command Palette. 
3. In the Command Palette's search bar type “settings.json” and from the drop-down menu select "Open User Settings JSON". It will open the settings.json file.
4. Add the text embedded within this scope `"workbench.colorCustomizations": {...},` to the settings.json. So, the final text in the file looks like this:

```json
{

"security.workspace.trust.untrustedFiles": "open",

"[phs]": {"editor.wordBasedSuggestions": false },

"workbench.colorCustomizations": {
    "editor.selectionBackground":
    "#FFFF96", 
    // 'you can set other color'
    "editor.findMatchBackground":
    "#FFFF96", 
    // 'you can set other color'
    "editor.selectionHighlightBackground":
    "#8f0541d4", 
    // 'required important'
    "editor.findMatchHighlightBackground":
    "#00000000", 
    // 'required important'
    "editor.wordHighlightBackground":
    "#00000000", 
    //'required important'
    "editorBracketMatch.border":
    "#FF0000", 
    //'you can set other color'
    "editorBracketMatch.background":
    "#0052cc" 
    // 'you can set other color'
},

"settingsSync.ignoredSettings": []
}

```

5. Save the settings.json file. You're done! VS Code may need to be restarted.