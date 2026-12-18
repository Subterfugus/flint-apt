# flint-apt

This is where [Flint](https://github.com/Subterfugus/flint) gets its own updates: a signed
apt repository with Flint's packages. Flint sticks check it by themselves and show what's new
with their other updates.

**There's nothing to download here.** To get Flint, go to its
[releases page](https://github.com/Subterfugus/flint/releases/latest).

Everything here is signed with Flint's update key. A stick installs nothing from here that
the key didn't sign, and nothing except the packages Flint supplies itself. The fingerprint
of the key is `4F23 6062 7DA8 8D0D 2B55 D8EF C2FB 6C56 F1D9 9F81`.

The packages are [GPL-3.0-or-later](https://github.com/Subterfugus/flint/blob/main/LICENSE)
unless their `copyright` file says otherwise. The source code of each one is in the
[Flint repository](https://github.com/Subterfugus/flint/tree/main/packages), at the commit in
its version number. For example, `…gf6dac5e` was built from commit `f6dac5e`.

Flint also supplies four packages built from [Debian's Plymouth source](https://deb.debian.org/debian/pool/main/p/plymouth/).
The build scripts for [24.004.60-5+0flint1](https://github.com/Subterfugus/flint/blob/image-20261216-020946/tools/build-plymouth.sh)
and [24.004.60-5+0flint2](https://github.com/Subterfugus/flint/blob/ba26751/tools/build-plymouth.sh)
list the upstream fixes. The second build adds [Flint's startup screen](https://github.com/Subterfugus/flint/tree/ba26751/tools/plymouth).
Both versions stay available so the first public image can upgrade automatically.
