# Crumpet Music

The music that [Crumpet Market](https://github.com/OnCrumpet/Crumpet-Market) plays on a
TV. The app fetches it from this repository's releases the first time the music is on,
checks it against the SHA-256 written in the app, and keeps it on the device.

| Release | What is in it | SHA-256 |
|---|---|---|
| `c4-1` | `crumpet-music-c4-1.tar`: eight layers that play together, the chimes, and `track.json`, which says how they fit | `a4a3e25c36601940c435ecceb36bdb8531d765d2e5fbdff6a4dc366bde615e47` |

The music is made in code, with samples from the
[Versilian Community Sample Library](https://github.com/sgossner/VCSL), which are CC0.
The layers and chimes are Ogg Vorbis files.

**A released file is never changed or removed.** Every copy of Crumpet Market looks for
the exact file it was built with. New music gets a new release and a new name.
`scripts/music-pack.py` in Crumpet Market's repository packs it.
