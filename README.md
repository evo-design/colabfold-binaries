# colabfold-binaries

Prebuilt, pinned release tarballs of Sergey Ovchinnikov's native structure prediction and design ports:

- [colabfold-cuda](https://github.com/sokrypton/colabfold-cuda) for NVIDIA GPUs on Linux (x86_64 and aarch64).
- [colabfold-metal](https://github.com/sokrypton/colabfold-metal) for Apple silicon Macs.

They are the `colabfold` backend of [proto-tools](https://github.com/evo-design/proto-tools), which downloads
the right tarball for the machine and checks its checksum, so its users need no compiler or source build. To
use the models, start there. For how they work, and for each port's flags, read the upstream repositories.

This repository adds no models or kernels of its own. It pins the upstream commits, applies a few small patches
(`patches/`), and builds and tests each release. Tarballs are on the
[releases page](https://github.com/evo-design/colabfold-binaries/releases). `CLAUDE.md` describes how to build
and publish one.

## Credit

The ports are [Sergey Ovchinnikov](https://github.com/sokrypton)'s, shaped by discussions with
[Milot Mirdita](https://github.com/milot-mirdita) and [Christian Dallago](https://github.com/sacdallago).
Please credit them, and cite the publication of each model you run, as
[colabfold-cuda's README](https://github.com/sokrypton/colabfold-cuda#credits-and-licence) asks. Their code is
Beerware ([colabfold-cuda](colabfold-cuda/LICENSE), [colabfold-metal](colabfold-metal/LICENSE)), and every
tarball ships that notice. Model weights are not included here. They download on first use and keep their own
authors' terms, listed in
[colabfold-cuda's "Weights and their terms"](https://github.com/sokrypton/colabfold-cuda#weights-and-their-terms).
