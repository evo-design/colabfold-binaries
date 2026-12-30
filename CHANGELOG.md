# Changelog

## 0.3.4

- colabfold-cuda `638d11975f50` (was f02dd10e7d1e), colabfold-cpp `4e221881fc27`
- colabfold-metal `295de4b2ebc6` (was 6891dfd482d1), colabfold-cpp `5a877db0958a`
- colabfold-cuda moves 77 commits, colabfold-metal 2. Metal's two change its Python tools and drop unused structs,
  so its ports fold as 0.3.3's do, and it does not have what follows. On CUDA:
  - Refused by name instead of dropped or misread: a malformed numeric flag, a job field a model cannot take, a key
    given twice, a misplaced modification, a broken template or alignment, and `cyclicChains` where a model has no
    support for it. An explicit null is an absent field.
  - Folds that can differ from 0.3.3's: RoseTTAFold3's and Chai-1's ranking and clash scores follow their own code;
    a job's conformers are drawn at its own seed; an amino acid with no CCD parent (PXZ) is UNK; a query-only
    alignment gives Protenix-2 and Mol-1 one row, not two; metal bonds, crosslinks, mmCIF templates and per-copy
    AlphaFold 2 alignments are read correctly in more cases. ESMFold2's `token_res_ids` are the structure's residue
    numbers.
  - A sample whose atoms are not finite, or an output cut short by a full disk, fails its job.
  - New: cyclic chains, and `--model=openfold3`, `protenix1`, `helixfold3` (non-commercial weights) and `ofold`.
- `patches/cuda/0001` (`--save-pde`) is regenerated against the new `af3.cu`: the same flag and output. `ofold` has
  its own command line and does not take it.

## 0.3.3

- colabfold-cuda `f02dd10e7d1e` (was 704870d21d4a), colabfold-cpp `8ac497b13579`
- colabfold-metal `6891dfd482d1` (was f44d58d127ff), colabfold-cpp `5a877db0958a`
- Both ports move to their current tips: 102 commits on colabfold-cuda, 67 on colabfold-metal. What reaches
  our backend: every model's weights now come from af3-any-model and a port takes `--weights=<dir>`;
  Protenix-2, Mol-1 and OpenDDE take the stock 449-wide `target_feat`; a chain's trailing A3M insertions no
  longer cross into the next chain; RF3's units are atomworks 3.0.4 and Boltz-2's template alignment is stock;
  `--seed`, `--seeds` and `--samples` are read strictly, and a served job's `--seed` wins over the server's
  `--seeds`; output chains are named by the job's ids; `--batch`, `--serve` and `--server` are on every port;
  `--pair-by=species|taxid` and `--affinity=<chain>` are new.
- `patches/cuda/0002` (`--split-compile 1`) is gone: upstream compiles in one piece on every build machine
  (colabfold-cuda #110). The reproducibility test now reads that from the staged tree instead.
- `patches/metal/0006` (a served fold refuses a flag it does not read) is gone: upstream refuses it in
  `cf-af3`, `cf-af2` and `cf-ef2`.
- `patches/metal/0001` grows a part it did not need before. Upstream stopped making the confidence head's PDE,
  since nothing of its own reads it (colabfold-metal `39e3073`, after colabfold-cuda #81), which would have
  left `--save-pde` writing an empty matrix. The head is made again when `--save-pde` asks for it and skipped
  otherwise, so Metal answers the flag as CUDA does, and a fold that does not ask for it keeps upstream's
  saving.

## 0.3.2

- colabfold-cuda `704870d21d4a` (unchanged), colabfold-cpp `4e821d1eb3aa`
- colabfold-metal `f44d58d127ff` (unchanged), colabfold-cpp `730ffa12d827`
- Boltz-2 only, both ports: the paired block's query row takes no pairing key (`patches/cuda/0003`,
  `patches/metal/0007`, in colabfold-cpp's `boltz_pool.h`). Boltz-2's own MSA step keys it 0, and its pairing
  then lays the query out a second time as a paired row under the query row every fold already has. A paired
  chain now holds the query once. IntelliFold-2, which shares the function, is unchanged.
- A patch may now touch `cpp/` when it touches nothing else and its counterpart on the other side changes the
  same lines (tested).

## 0.3.1

- colabfold-cuda `704870d21d4a` (unchanged), colabfold-cpp `4e821d1eb3aa`
- colabfold-metal `f44d58d127ff` (unchanged), colabfold-cpp `730ffa12d827`
- Metal only: a served fold (`--server=<dir>`) refuses a job flag it does not read, by name, as CUDA's does
  (`patches/metal/0006`, in `cf-af3`, `cf-af2` and `cf-ef2`). It folded as though the flag were not there, so a
  setting Metal lacks was dropped without a word. The job fails and the server stays up. The served-fold GPU
  test hands a server an unknown flag on both ports.

## 0.3.0

- colabfold-cuda `704870d21d4a` (was b3b5187eb624), colabfold-cpp `4e821d1eb3aa`
- colabfold-metal `f44d58d127ff` (was ddc4bf2b3058), colabfold-cpp `730ffa12d827`
- Renamed from localfold-binaries: tarballs are `colabfold_binaries-<version>-<variant>-<platform>.tar.gz` and
  unpack as `<site-packages>/colabfold_binaries/` (not `colabfold/`, the ColabFold package's import name), the
  manifest records `colabfold_binaries_commit`, the toolchains are `colabfold-build-<variant>` and `build.sh` builds
  in `/tmp/colabfold-binaries-build/`. Upstream's own names stay: `~/.cache/localfold` and `LOCALFOLD_*`.
- Upstream since 0.2.0. Both ports: AlphaFold 3's chain-id rule (summary `chain_ids` one entry per chain,
  `templateIndices: null` for an empty map, crosslinkers regenerated), and zero-churn sampler steps no longer inject
  noise. CUDA only: AF2 takes up to four independent template slots; rfd4p refuses an unindexed ligand or ion, as
  upstream does; cf-bioemu2's FP8 is off by default (`--fp8` opts in); colabfold-cpp's structural JSON/CIF
  boundary, Helico's embedded conformers, `--contacts=mfold`, and CIF connection conventions.
- The two ports now pin different colabfold-cpp commits (CUDA's descends from Metal's), as their upstreams do.
- Nothing lands under `$HOME` given `--weights-dir`, `--ccd-dir`, `XDG_CACHE_HOME` (Metal) and `CUDA_CACHE_PATH`
  (CUDA): `patches/metal/0004` puts Metal's GEMM list under `XDG_CACHE_HOME` when it is set (it always wrote to
  `~/.cache/localfold/metal`), and `0005` gives Metal's `cf-rfd4p` CUDA's `--ccd-dir`. A GPU test runs every port
  with an empty `$HOME` and checks it stays empty.
- `bump.sh` stages a moved submodule, so its repo tests see the new pin (they failed after every move).

## 0.2.0

- colabfold-cuda `b3b5187eb624` (unchanged), colabfold-metal `ddc4bf2b3058` (new), colabfold-cpp `f7a6a02f043b` in both
- A `metal` variant for `darwin-arm64` (Apple silicon, macOS 13 or newer): colabfold-metal's af3, af2, ef2 and rfd4p
  with the featurisers, built with the Xcode command line tools and tested on an Apple GPU. It needs no `lib/`: the
  ports link only the system's frameworks and libraries, and upstream links zstd's decoder in statically.
- `patches/metal/`: `0001` gives Metal's `cf-af3` the same `--save-pde` as CUDA's (the `pde` key in
  `<stem>_confidences.json`, served jobs included); `0002` names the embedded kernel sources relative to the source
  root, so no checkout's path ships; `0003` builds for macOS 13.0, the first with Metal 3.0, which the kernels
  compile as at run time (the Metal 4 paths stay behind `@available(macOS 26.0, *)`).
- `scripts/stage_source.sh` takes the upstream to stage (`cuda` or `metal`), and `scripts/bump.sh` moves
  colabfold-metal too (`--colabfold-metal=<ref>`).
- `release.sh` builds, tests and publishes from a Mac as from Linux, `--add-platform` included; the tarball tier
  also checks a downloaded tarball from a clone without its submodules, skipping only what reads an upstream checkout.
- Tarballs record no owner: every member is uid/gid 0 with empty user and group names (0.1.1's and 0.1.2's CUDA
  tarballs carried their builder's), and the tarball tier checks it on every platform. The CUDA GPU code is
  unchanged from 0.1.2: a rebuild lists the same cubins.

## 0.1.2

- colabfold-cuda `b3b5187eb624`, colabfold-cpp `f7a6a02f043b` (was `d136a12e8f5b` / `cd05bd71cca1`)
- Upstream's 148 commits since 0.1.1, mostly fixes. Among them: Chai-1 computes ipTM as chai-lab does and
  frees its pair-track scratch between MSA blocks; cf-af3 frees the confidence heads' chunks between
  samples, counts a deep alignment against the card's memory, recycles without the graph when short of it,
  and saves the best seed's embeddings and distogram (not the last's); a missing barrier in two softmax
  kernels; cf-af2 gives X its own residue type; rfd4p puts C_CRD in the design's frame before refolding,
  gives simultaneous runs their own work directories and stops when an output can't be written; Boltz-2
  keeps a modified residue's atoms past the 24th; RF3 resolves symmetric side chains in its confidence
  stage; cf-ef2 --exact stays float32 when short of room; Helico joins cf-af3's models.
- `0001-af3-save-pde.patch` rebased onto upstream's error handling around `writeStructure`.

## 0.1.1

- colabfold-cuda `d136a12e8f5b`, colabfold-cpp `cd05bd71cca1` (unchanged)
- `build.sh` runs the toolchain through the fixed `/tmp/localfold-binaries-build/toolchain-<variant>-<platform>`: for `sm_100` and newer, nvlink records its `-L` paths in the fatbin, so 0.1.0's `cu128` binaries carried the build machine's toolchain path. A tarball test now rejects any path from the build machine.

## 0.1.0

- colabfold-cuda `d136a12e8f5b`, colabfold-cpp `cd05bd71cca1`
- `0001-af3-save-pde.patch`: `cf-af3 --save-pde` adds the PDE matrix to `<stem>_confidences.json`
- `0002-build-split-compile-1.patch` and a fixed build directory: one commit builds the same cubins on any machine
- `lib/` bundles libstdc++ 16.2.0, libgcc_s and libzstd 1.5.7 (the ports dlopen it for af3-any-model's `*.bin.zst` weights), so a host needs only glibc 2.28 and the NVIDIA driver
- Variants `cu126` (CUDA 12.6.85) and `cu128` (CUDA 12.8.93, with `sm_100a` beside `sm_100` for the B200's tcgen05 kernels); ports af3, af2, ef2, rfd4p; glibc 2.28 baseline
- `cu128` for `linux-aarch64` too (GH200, GB200, DGX Spark), from the same pinned toolchain
