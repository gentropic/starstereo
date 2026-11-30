# StarStereo

A stereonet program for structural geology, for Windows (3.1 with Win32s, to 11) and DOS. Written in 2026, the way
it could have been written in 1993.

**Site and downloads: https://gentropic.org/starstereo/**

This repository holds only the site. The downloads (the ZIP, the floppy-disk images, the User's Guide) are attached
to its [releases](https://github.com/gentropic/starstereo/releases), and the page's `SHA256SUMS.TXT` lists their
hashes; the publish workflow fetches the newest release's files and checks them against it.

StarStereo's source, its tests and the guide's sources are in
[gentropic/auditable](https://github.com/gentropic/auditable/tree/main/tools/starstereo), where this site is built
(`node release/release.mjs`, then `node release/site.mjs <this folder>`).

MIT licence. Made by Arthur Endlein Correia, Geoscientific Chaos Union, with Claude.
