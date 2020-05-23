# The guifont option

Neovim provides the [guifont][1] option. The following syntax is understood by Eovim:

```vim
set guifont=Font:FontSize
```

If you have whitespaces, you can prefix them with a backslash. In the example below, we use the font [Fira Code][2] with a font size of 13 pt: 


```vim
set guifont=Fira\ Code:13
```


[1]: https://neovim.io/doc/user/options.html#'guifont'
[2]: https://github.com/tonsky/FiraCode