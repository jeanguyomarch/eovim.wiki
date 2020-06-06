Neovim proposes the [linespace](https://neovim.io/doc/user/options.html#'linespace') option, which is implemented by Eovim. You may provide any strictly positive value to change the spacing between lines:

```vim
set linespace=4
```

To restore it to Eovim's default, set it to zero:

```vim
set linespace=0
```


The image below shows an example with the default line space:

[[/img/linespace-default.png]]

By comparison, below is the same window after setting a line space of 4:

[[/img/linespace-4.png]]