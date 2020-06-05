
Neovim provides the [guicursor][1] option to control the aspect, color and blink of the cursor.
The following example of configuration provides a cursor that does not blink, and changes aspect when replacing or inserting.

```vim
set guicursor=a:blinkon0
set guicursor+=n-v-c:block-Cursor
set guicursor+=i:ver20-iCursor
set guicursor+=r:hor20-iCursor
```

You can change the color of the cursor by creating a *highlight group* and setting `guifg` (other parameters will be ignored). The example below shows how the default cursor color can be restored:

```vim
highlight Cursor guifg=#3399FF
```

[1]: https://neovim.io/doc/user/options.html#'guicursor'