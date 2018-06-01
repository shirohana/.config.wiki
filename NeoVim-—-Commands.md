### Buffer Commands
Command       | Description
-------       | -----------
`:NextBuffer` | Switch to next buffer. Used to integrate with [vim-ctrlspace][ctrlspace]
`:PrevBuffer` | Switch to previous buffer. Used to integrate with [vim-ctrlspace][ctrlspace]

### Window Commands
Command             | Description
-------             | -----------
`:ToggleZoomWindow` | Maximize/Equalize windows

### Terminal Commands
Command        | Description
-------        | -----------
`:ClearScroll` | Clear scroll history of current terminal buffer

### Plugin Commands
Plugin                 | Command                | Description
------                 | -------                | -----------
[CtrlSpace][ctrlspace] | `:RenameTabLabel`      | Rename label of current tab, wrap to force refresh tabline
&nbsp;                 | `:LoadWorkspace`       | Show workspace list to load, wrapped by [fzf.vim][fzf]
&nbsp;                 | `:SaveWorkspace`       | Save current workspace, or prompts to provide workspace name
&nbsp;                 | `:SaveWorkspacePrompt` | Save workspace with prompt

### Helper Commands
Command        | Description
-------        | -----------
`:SyntaxCheck` | Print current highlighted syntaxes at cursor position

[ctrlspace]: https://github.com/shirohana/environment/wiki/NeoVim-%E2%80%94-Plugin-Key-Mappings#ctrlspace