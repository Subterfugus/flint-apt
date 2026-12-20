# flint-apt

This is where [Flint](https://github.com/Subterfugus/flint) gets its own updates: a signed
apt repository with Flint's packages. Flint sticks check it by themselves and show what's new
with their other updates.

**There's nothing to download here.** To get Flint, go to its
[releases page](https://github.com/Subterfugus/flint/releases/latest).

Everything here is signed with Flint's update key. A stick installs nothing from here that
the key didn't sign, and nothing except the packages Flint supplies itself. The fingerprint
of the key is `D557 0559 CF3B 61AC C5E0  6F11 5662 C3D3 6B79 8002` (since 20 December 2026;
the key is in Flint's repository, [`tools/repo/keys/`](https://github.com/Subterfugus/flint/tree/main/tools/repo/keys)).
Publications before then were signed with the first key, `4F23 6062 7DA8 8D0D 2B55  D8EF C2FB 6C56 F1D9 9F81`.

## The update key changed (December 2026)

On 20 December 2026 the first key was lost, and a new one replaced it. Nothing was stolen.
A stick made before then knows only the old key, so it stops getting Flint's own updates
(Debian's and the apps' updates carry on).

**Who needs to do this:** anyone with a Flint stick made from the release of
16 December 2026 (or from an earlier test version), once per stick. Sticks made from a
later release already know the new key.

**What to do:** on the stick, with internet, open **Konsole** (Start menu, type `Konsole`).
Copy this line **from this page on github.com**, paste it with **Ctrl+Shift+V**, press
**Enter**, and type your password when asked:

```
k=$(mktemp) && echo 'mDMEaygl5RYJKwYBBAHaRw8BAQdA9NfAHI7RuK03E0EJLsQUIpmvhV6DU+ujxx0WmTMqcsi0GUZsaW50IGFyY2hpdmUgc2lnbmluZyBrZXmIkwQTFgoAOxYhBNVXBVnPO2GsxeBvEVZiw9NreYACBQJrKCXlAhsDBQsJCAcCAiICBhUKCQgLAgQWAgMBAh4HAheAAAoJEFZiw9NreYACJ70A/2bTqQyMtm2uo0Uk9OUwKFAfr821uB5ncW7ooK0T/kQpAQDKZaGMkzVJQ8U4a25y9Ztbti+xWV/PujPgFZtCYL0QDg==' | base64 -d > "$k" && echo 'a863d38e5edb418451771d2fa73c8c22bff09af25c3a73709a1f167e76daecdb  '"$k" | sha256sum -c --quiet && sudo install -m 0644 "$k" /usr/share/keyrings/flint-archive-keyring.pgp && rm -f "$k" && sudo rm -f /etc/apt/apt.conf.d/60flint-own-source-away && echo 'Done: this stick now trusts the new Flint update key. Checking for updates:' && sudo apt-get update
```

It says `Done: this stick now trusts the new Flint update key.`, then checks for updates.
The line holds the new key's public half. It checks that the key arrived whole (a line
cut short while copying changes nothing), puts it at
`/usr/share/keyrings/flint-archive-keyring.pgp`, and changes nothing else. The next update
of Flint writes the same key there again. More in
[Flint's README](https://github.com/Subterfugus/flint#flints-update-key-changed-december-2026).

## How it is published

[`.github/workflows/publish.yml`](.github/workflows/publish.yml) builds Flint's packages
from Flint's `main`, signs them with the key (kept as a secret of this repository) and
commits the result here. It publishes only when started by hand.

## Licences and source

The packages are [GPL-3.0-or-later](https://github.com/Subterfugus/flint/blob/main/LICENSE)
unless their `copyright` file says otherwise. The source code of each one is in the
[Flint repository](https://github.com/Subterfugus/flint/tree/main/packages), at the commit in
its version number. For example, `…gf6dac5e` was built from commit `f6dac5e`.

Flint also supplies four packages built from [Debian's Plymouth source](https://deb.debian.org/debian/pool/main/p/plymouth/).
The build scripts for [24.004.60-5+0flint1](https://github.com/Subterfugus/flint/blob/image-20261216-020946/tools/build-plymouth.sh)
and [24.004.60-5+0flint2](https://github.com/Subterfugus/flint/blob/ba26751/tools/build-plymouth.sh)
list the upstream fixes. The second build adds [Flint's startup screen](https://github.com/Subterfugus/flint/tree/ba26751/tools/plymouth).
Both versions stay available so the first public image can upgrade automatically.
