# Detect when Eovim is running

It may be interesting to write Eovim-specific configuration in your [`init.vim`][1] file. When Eovim starts, it sets the variable `g:eovim_running` to a strictly positive integer, before sourcing `init.vim`.
The code snippet below shows how to use it to enable conditional configuration:

```vim
if exists("g:eovim_running")
  " write eovim-specific configuration
endif
```

Setting manually this variable is *undefined behavior*.


# Autocmd Events

Eovim controls the [autocmd][2] group named `Eovim`. It sends `User` autocommands with the following flags:

- `EovimReady`: called when Eovim's GUI is fully attached to neovim
- `EovimCapsLockOn`: called when the CapsLock are enabled
- `EovimCapsLockOff`: called when the CapsLock are disabled

To call your code, write something like this in your `init.vim` file:

```vim
function! DoSomething()
  " Write your code here
endfunction

augroup Eovim
   autocmd!
   autocmd User EovimReady call DoSomething()
   autocmd User EovimCapsLockOn call DoSomething()
   autocmd User EovimCapsLockOff call DoSomething()
augroup END
```

[1]: https://neovim.io/doc/user/starting.html
[2]: http://vimdoc.sourceforge.net/htmldoc/autocmd.html