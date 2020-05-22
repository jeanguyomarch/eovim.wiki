# What is externalized UI?

A great feature of [neovim][2] is the [externalized UI][1]. It defers to the GUI client the rendering of UI widgets such as the command-line, the tabs or the completion popup; allowing a better user experience.
They are all *enabled by default*.

## True colors

Neovim can display terminal colors (e.g. 256-colors) as well as true colors (24-bits-colors).
In Eovim, we chose to force the use of *true colors*. It is **not possible** to make neovim run in the *termcolors* mode.

## Command-Line

The command-line in neovim is the area where you enter commands. Eovim displays it when a strictly positive value is set for:

```vim
let g:eovim_ext_tabline = 1
```


## Wildmenu

Wildmenu is the completion that appears when editing the command-line. Eovim displays it when a strictly positive value is set for:

```vim
let g:eovim_ext_wildmenu = 1
```


## Completion Popup

The completion popup is the "omnifunc completion". Eovim displays it when a strictly positive value is set for:

```vim
let g:eovim_ext_popupmenu = 1
```

## Tabs Line

The tabs line is where the part of the screen where tabs' titles are written. Eovim displays it when a strictly positive value is set for:

```vim
let g:eovim_ext_tabline = 1
```

[1]: https://neovim.io/doc/user/ui.html
[2]: https://neovim.io/