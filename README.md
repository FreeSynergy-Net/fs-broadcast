# FreeSynergy Broadcast — show something, and bring it everywhere

**Record once, send it to many places, and keep your stream key secret.**

This repository is the program Broadcast. It holds no code: the code of the old program is gone (the program is replaced, not rebuilt, and the old package is obsolete). The program becomes a description (forms, texts, icon, packaging) over the module broadcast once that module is in the catalog; until then this repository only keeps its packaging files.

## Where each part of the old program went

1. The relay (receive one RTMP stream, send it to many RTMP or RTMPS targets, record it as FLV, the pre-authentication limits): the module `fs-module-broadcast` (crate `fs-broadcast-relay`, which has moved on from the copy this program carried).
2. Streams, targets, recordings, checks and the commands on them: kinds and words of the module `fs-module-broadcast` (sheet kinds on the object host), not code of this program.
3. Stream keys (shown once, only a hash kept): the vault family of the core; the module uses it.
4. The window and the dashboard (the frontend `simple` with sample data): dropped. The window is made from forms by the engines; nothing of the old window is kept usable.
5. The server and the client over the local socket (`streaming.capnp`): dropped; the contract of the module replaces it.
6. The command `fs-broadcast` (starter and `serve`): the starter of the program opens its description; no own binary.

## Part of FreeSynergy

FreeSynergy is a family of programs that are free for everyone, forever, and that keep your data yours. The documentation, the manifesto and the overall plan live in [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation); the reading version is at <https://freesynergy.github.io/fs-documentation/>.

Licence: MIT OR Apache-2.0.

Prepared with the help of an AI assistant (Claude).
