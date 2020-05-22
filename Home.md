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
