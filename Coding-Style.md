## The Linux Coding Style

The coding style used by Eovim follows the same guidelines than the [Linux coding style][1]. The rationale is quite simple:

- It is already well-documented.
- A `clang-format` file already exists.
- I, personally, find it easier to **read** than the Google or LLVM coding styles.

80 columns are not enforced [for the reasons motivated by Torvalds][2]. The limit is arbitrarily set to 100.
It is not following Linux just to follow Linux, but because it is easier to just adhere to something and settle with it... at least for something as subjective as a coding style.

## Data types

For the same reasons than listed in the [Linux coding style][1], try not to use `typedef`, prefer the explicit use of `struct`, `enum` and `union`.


## Lint

Pull requests lint the code for violations of the coding style, by running [`clang-format`](https://clang.llvm.org/docs/ClangFormat.html) on the whole code base.
You can apply automatic formatting it yourself by running:

```bash
sh ./scripts/format.sh
``` 

[1]: https://www.kernel.org/doc/html/latest/process/coding-style.html
[2]: https://lkml.org/lkml/2020/5/29/1038
