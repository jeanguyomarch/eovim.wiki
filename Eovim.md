# Interfacing with vimscript

Eovim controls the [autocmd](http://vimdoc.sourceforge.net/htmldoc/autocmd.html) group named `Eovim`. It sends `User` autocommands with the following flags:

- `EovimRead`: called when Eovim's GUI is fully attached to neovim
- `EovimCapsLockOn`: called when the CapsLock are enabled
- `EovimCapsLockOff`: called when the CapsLock are disabled

To call your code, write something like this in your `init.vim` file:

```vim
function! GuiSetup()
  " Set the font to "Fira Code" with size 13.
  set guifont=Fira\ Code:13
endfunction

augroup Eovim
   autocmd!
   autocmd User EovimReady call GuiSetup()
   " autocmd User EovimCapsLockOn call DoSomething()
   " autocmd User EovimCapsLockOff call DoSomething()
augroup END
```

