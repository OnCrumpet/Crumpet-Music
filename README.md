# Crumpet Music

> **The background music now lives in [Crumpet-BGM](https://github.com/OnCrumpet/Crumpet-BGM).**
> New music goes there. This name is kept for Crumpet Music, a music app that has not been
> started.
>
> Crumpet Market 0.12.0 still fetches the music from here, at commit `0149f10`. So this
> repository is never deleted, made private or created anew, and its history is never
> rewritten: the app's code is added on top of it.

The music that [Crumpet Market](https://github.com/OnCrumpet/Crumpet-Market) plays on a
TV. The app fetches it from here the first time the music is on, checks it against the
SHA-256 written in the app, and keeps it on the device.

| File | What is in it | SHA-256 |
|---|---|---|
| `crumpet-music-c4-1.tar` | Eight layers that play together, the chimes, and `track.json`, which says how they fit | `a4a3e25c36601940c435ecceb36bdb8531d765d2e5fbdff6a4dc366bde615e47` |

The music is made in code, with samples from the
[Versilian Community Sample Library](https://github.com/sgossner/VCSL), which are CC0.
The layers and chimes are Ogg Vorbis files.

**A file here is never changed or removed, and the history is never rewritten.** Every
copy of Crumpet Market asks for the exact file, at the exact commit, that it was built
with. New music gets a new name.
`scripts/music-pack.py` in Crumpet Market's repository packs it.

## Licence

The music is **not** under an open licence: all rights are reserved, and Crumpet's apps may
download and play it. [LICENSE.md](LICENSE.md) says what that allows. It covers every file
here, also at the older commits that the apps ask for.
