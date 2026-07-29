# vbcc source mirror

This repository is an unofficial Git mirror of the vbcc source distribution.

- Upstream project: [compilers.de/vbcc](http://www.compilers.de/vbcc.html)
- Git mirror: [siemens-mobile-hacks/vbcc](https://github.com/siemens-mobile-hacks/vbcc)

The upstream archive can be imported with [`sync-sources.sh`](./sync-sources.sh).

## Installation

Arch Linux (AUR):

```bash
yay -S vbcc-git
```

Homebrew:

```bash
brew install siemens-mobile-hacks/tap/vbcc
```

The Homebrew formula builds all 21 backends compatible with the current vbcc
core. Legacy or experimental modules which do not compile in the upstream
snapshot are excluded.
