# Aperture has moved into the Halcyon repository

This C++ Aperture is retired. Its replacement is Aperture in the Halcyon repository (GitHub `HalcyonGrid/halcyon`),
`src/Halcyon.Aperture`: a C# executable, also named `aperture`, on .NET 11 and ASP.NET Core, versioned and shipped with
Halcyon, decided in Halcyon's ADR 0027. It began as [f-stop](https://github.com/kf6kjg/f-stop), the C# re-implementation
of this server, and keeps this server's HTTP interface, its capability URLs and its control protocol; the few places it differs, and
why, are listed in its `docs/aperture/api.md`. Do not develop it here any more; this repository should be archived.

Where it is now (Halcyon, branch `master`, tagged `v10.0.0`):

| Here | In Halcyon |
| --- | --- |
| the server (`*.cpp`, `*.h`, `CMakeLists.txt`) | `src/Halcyon.Aperture/` (C#, a port: none of the C++ code is carried over) |
| `README.md` | `docs/aperture/README.md` (for operators) |
| the HTTP interface, as `request_handler.cpp` implements it | `docs/aperture/api.md`, with a list of the places the C# server differs and why |
| `aperture.sample.cfg` | `bin/aperture.sample.toml` (settings are TOML now) |
| Windows and Ubuntu binary releases | the release of Halcyon itself, which contains the `aperture` executable |

**Moving an installation.** Replace `aperture.exe` with the `aperture` of a Halcyon 10.x release and keep its place and its
port. Until 11.0 an `aperture.cfg` beside the executable is still read, with a warning, when there is no `aperture.toml`;
the key-by-key table for moving to the new file is "Moving from the C++ Aperture" in `docs/aperture/README.md`. Cloud
Files storage is not supported any more, so assets must be on WHIP.

**This repository stays as it is.** Its history, releases and branches are kept for reference: this code is the
behaviour reference the C# server was held to.
