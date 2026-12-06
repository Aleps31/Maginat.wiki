# Sources, licenses and building

[Italiano](IT-Sorgenti-e-licenze) · **English** · [Español](ES-Codigo-fuente-y-licencias)

## License

Maginat's original code is under **GPL-2.0** (see `LICENSE` in the repository). Every included package keeps its **own license**: the full list, with the texts, is in the system (`LICENZE.txt`, `/usr/share/licenses`).

## Source code

- Build scripts and configuration are in the [repository](https://github.com/Aleps31/Maginat), in the `build/`, `system/` folders and in those of each version (`0.1.1/`, `0.1.2/`, `0.1.3/`, `0.1.4/`: scripts in `build/`, files in `overlay/`).
- Source archives are attached to every release: the base sources in release 0.1, newer packages in the later ones. For 0.1.4 it is `maginat-0.1.4-sources.tar` (it includes the kernel configuration).
- In the system, `SOURCE-CODE.txt` explains where to find the sources of each package.
- Official binaries (for example Mullvad Browser, LibreOffice, Tutanota) come from the original projects.

## Notes

Maginat is not affiliated with the projects it includes.

Created by Aleps31: the author built the LFS base and designed and integrated the system; the Python, C and shell code was written and fixed together with Claude (Anthropic).
