<div align="center">

<img src="logo.svg" alt="" width="88">

### purgd

**Clean system. No surprises.**

A disk cleaner for Linux that explains before it cleans.

[Get purgd](https://github.com/purgdhq/purgd#install) &nbsp;&nbsp; [How it works](https://github.com/purgdhq/purgd#how-it-works) &nbsp;&nbsp; [Contribute](https://github.com/purgdhq/purgd/blob/main/CONTRIBUTING.md)

</div>

---

Most cleaners show a big number and a button. purgd tells you what each item is, what happens if it goes and whether it comes back, then moves only what you choose to the Trash, so you can undo it.

```sh
curl -fsSL https://raw.githubusercontent.com/purgdhq/purgd/main/install.sh | sh
```

**What we care about**

- **Explain first.** Every item comes with plain words.
- **Nothing surprising.** Scanning changes nothing. Cleaning asks first, with the exact size.
- **Undo is normal.** Cleaning moves to the Trash, the same one your file manager uses. What goes for good, such as old kernels, says so first.
- **Local first.** No telemetry, no account. Private folders are sized, never listed.
- **Free and open.** GPL-3.0-or-later, all of it, with no paid tier.

**Help wanted**

purgd knows over 200 places so far, from package caches to build output. Adding the next one is a small, friendly first contribution: see [catalog entries](https://github.com/purgdhq/purgd/blob/main/CONTRIBUTING.md#catalog-entries). Found something odd? [Open an issue](https://github.com/purgdhq/purgd/issues/new/choose).
