# Open SubSpace

**SubSpace, written again from the wire up.**

SubSpace is a top-down multiplayer space shooter from 1997. Ships drift; bullets and bombs
carry your momentum with them; a map is 1024×1024 tiles of asteroid and wall, with flags to
take and a team to take them from. When the publisher walked away, the players kept it
running themselves — and they still are.

Open SubSpace is that game rebuilt in Rust so that it outlives the binaries it grew up in:
a new client, a zone server that runs existing zones unchanged, and a shared core anyone can
build on. Not an emulator and not a fork — every packet, file format and physics rule
implemented fresh, and checked against the software that is still running.

| Repository | What it is | Licence |
|---|---|---|
| [oss-client](https://github.com/osubspace/oss-client) | The game client, plus a headless bot | GPL-2.0-or-later |
| [oss-server](https://github.com/osubspace/oss-server) | The zone server. Runs an existing ASSS zone directory unchanged | GPL-2.0-or-later |
| [oss-core](https://github.com/osubspace/oss-core) | The shared half: packets, transport, map and settings formats, physics, and a conformance suite anyone can run | MIT |
| [oss-web](https://github.com/osubspace/oss-web) | The source of [osubspace.com](https://osubspace.com) | MIT |
| [oss-freeware](https://github.com/osubspace/oss-freeware) | Ready-to-run Continuum-capable builds of the client, the zone server and the bot. Downloads only, no source | Freeware (not open source) |

**Downloads.** Ready-to-run builds for Windows, macOS (Apple Silicon) and Linux are on the
releases pages of [oss-client](https://github.com/osubspace/oss-client/releases),
[oss-server](https://github.com/osubspace/oss-server/releases) and
[oss-core](https://github.com/osubspace/oss-core/releases), starting with 0.1.0-dev10.
Continuum-capable builds of the client, the zone server and the bot, which can also join
zones that require Continuum's encryption, are on the
[oss-freeware releases page](https://github.com/osubspace/oss-freeware/releases); they are
freeware, not open source. All of them are development pre-releases: early, changing from
one build to the next, and certain
to have bugs. [osubspace.com](https://osubspace.com) lists them all in one place.

**Found a bug?** Please open an issue in the repository the program came from.
**Found a security problem?** Please report it privately instead, as each repository's
`SECURITY.md` explains.
