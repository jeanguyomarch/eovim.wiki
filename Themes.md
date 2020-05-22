# A word about Edje

[Edje][1] is the theming engine of the [EFL][2], the GUI toolkit used by Eovim. It consists in a descriptive language that is compiled into a theme file (`.edj`) and loaded at run-time by Eovim.
Thanks to *signals* and *scripts* mechanisms, Eovim can interact with its theme, which pretty much lives as an autonomous plug-in.

# Theme configuration

The theme has been designed to offer a richer user experience than what neovim offers. 
They are subjective, and therefore not universal. They can be enabled/disabled on demand
by setting variables from your vimscript configuration. Note that they are read only
when eovim starts!


## Visual Bell

Neovim may send [visual_bell][3] events. Set a strictly positive value to *enable*:

```vim
let g:eovim_theme_bell_enabled = 1
```

This is *disabled* by default in the theme `default`. 


## React to key press

Every time you press a key, Eovim's theme will send visual indicator. Set a strictly positive value to *enable*: 

```vim
let g:eovim_theme_react_to_key_presses = 1
```

This is *enabled* by default in the theme `default`.


## React to caps lock

Because caps lock cause different commands to be run, it may come handy to be notified when caps lock are enabled. Set a strictly positive value to *enable*:

```vim
let g:eovim_theme_react_to_caps_lock = 1
```

This is *enabled* by default in the theme `default`. 


# Changing theme

Eovim currently ships with one theme, called `default`. If you happen to have written a theme, you can provide it 
to Eovim via the `--theme` option.




[1]: http://www.enlightenment.org/docs/themes/start
[2]: http://www.enlightenment.org/
[3]: https://neovim.io/doc/user/ui.html