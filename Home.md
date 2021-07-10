Welcome to Eovim's Wiki. On this page, you will find pointers to documentation that you are more likely to search for. Explore the pages on the right sidebar for more topics.

[[img/eovim.gif]]


# Features

- All configuration is through vimscript (`init.vim`).
- [Ligatures](Ligatures-Support)
- [Configurable and Animated Cursor](Cursor-Options)
- [Configurable Font](Changing-the-Font)
- [Configurable Line space](Line-Space)
- [Externalized Widgets](Externalized-UI)


# Configuration variables

Eovim can be controlled through vimscript by the following variables (exhaustive list):

- [`g:eovim_running`](Vim-scripting)
- [`g:eovim_theme_bell_enabled`](Themes)
- [`g:eovim_theme_react_to_key_presses`](Themes)
- [`g:eovim_theme_react_to_caps_lock`](Themes)
- [`g:eovim_theme_completion_styles`](Themes)
- [`g:eovim_ext_tabline`](Externalized-UI)
- [`g:eovim_ext_popupmenu`](Externalized-UI)
- [`g:eovim_ext_cmdline`](Externalized-UI)
- [`g:eovim_cursor_animated`](Cursor-Options)
- [`g:eovim_cursor_animation_duration`](Cursor-Options)
- [`g:eovim_cursor_animation_style`](Cursor-Options)



# Dependencies

As mentioned in the [README](https://github.com/jeanguyomarch/eovim/blob/master/README.md), you need the following dependencies to build and run eovim:

- [EFL][1], as the GUI toolkit;
- [Neovim][2], of course;
- [MsgPack-C][3], to encode and decode data to and from neovim;
- [CMake][4], to generate a build system;
- and the usual C build tools (compiler, make, etc.)

## Ubuntu (before 20.04)

```
add-apt-repository --yes ppa:niko2040/e19
apt install libefl-dev libmsgpack-dev cmake build-essential
```

## Ubuntu (from 20.04) and Debian (10 ?)

```
apt install libefl-all-dev libmsgpack-dev cmake build-essential
```


[1]: https://www.enlightenment.org
[2]: https://neovim.io
[3]: https://github.com/msgpack/msgpack-c
[4]: https://cmake.org/
