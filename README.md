# P2Rank

P2Rank predicts and ranks potential ligand-binding sites in protein structures.

P2Rank is developed by the [P2Rank project](https://github.com/rdk/p2rank). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `p2rank` · `2.5.1-r3`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/p2rank/2.5.1-r3/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/p2rank) and [GHCR](https://github.com/taffish/p2rank/pkgs/container/p2rank).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

P2Rank 2.5.1 includes `prank`, six model directories and `fpocket` for rescoring. The bundled chemical-component definitions support offline use. Desktop viewers such as PyMOL and ChimeraX are separate. BioJava may download additional definitions for uncommon inputs when network access is available.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install p2rank 2.5.1-r3
```

## Data and Databases

<details>
<summary>Resources, Databases, and Platform</summary>

#### Bundled models

The upstream release asset contains all six model directories used by the
packaged profiles. They occupy about 199 MiB and are covered by the pinned
P2Rank release SHA256. They are immutable image content, require no runtime
download, and need no host model mount. Training outputs are project-specific
inputs and are outside this runtime app's supported surface.

#### Chemical-component definitions

Normal offline prediction uses 56 reduced definitions extracted from the
pinned BioJava jar. The image copy stays read-only; every `prank` process
seeds a unique writable runtime cache under `/tmp`.

BioJava can request additional RCSB component definitions for uncommon input.
Those individual files are an optional mutable convenience cache, not a fixed
P2Rank model or a release-pinned production database. To persist them, create
an empty writable directory and set the app-specific host path:

```sh
mkdir -p "$HOME/.cache/taffish/p2rank/chemcomp/2.5.1"
TAFFISH_P2RANK_CHEMCOMP_CACHE_PATH="$HOME/.cache/taffish/p2rank/chemcomp/2.5.1" \
  taf-p2rank prank predict -f protein_with_ligand.pdb -o out
```

The app validates the host directory and binds it read-write at
`/p2rank-cache` on Docker, Podman, and Apptainer. Missing reduced definitions
are copied without overwriting existing files. Additional definitions may be
downloaded only if the selected backend permits network access and BioJava
actually requests them. There is no bulk app downloader: upstream BioJava
2.5.1's integration resolves individual components lazily and exposes no fixed
P2Rank cache bundle. For a reproducible project, preserve and checksum the
resulting directory or run offline with only the bundled definitions.

Paths containing whitespace, commas, colons, or glob characters are rejected
because they cannot be represented safely and consistently by all three
backend bind syntaxes. Missing, non-directory, non-writable, or unsafe paths
exit from wrapper preflight before a container backend is invoked.
On Docker, seeded and newly downloaded cache files retain the invoking user's
UID/GID instead of becoming root-owned host files.

#### Runtime write map

| Path | Writer | Lifetime |
| --- | --- | --- |
| `/tmp/taffish-p2rank-chemcomp.*` | launcher/BioJava | Per container when no persistent cache is selected |
| Backend `/tmp` | Java native extraction and smoke scratch | Per container |
| Wrapper working directory / `-o` | P2Rank and Fpocket | Host-persistent project output |
| `/p2rank-cache` | BioJava | Optional actual host bind selected by `TAFFISH_P2RANK_CHEMCOMP_CACHE_PATH` |

No runtime path writes to `/opt`, `/usr`, or another image-root directory.

</details>

## Quick Start

Use a local PDB structure (`protein.pdb`) and a fresh `p2rank_out/` path.

```sh
taf-p2rank-v2.5.1-r3 prank predict -f protein.pdb -threads 4 -visualizations 0 -o p2rank_out
```

Check `p2rank_out/` for `*_predictions.csv` and `*_residues.csv`; visualization files are disabled.

## Usage

Show upstream version and help:

```sh
taf-p2rank -- -v
taf-p2rank prank help
```

Predict pockets for one structure:

```sh
taf-p2rank prank predict -f protein.pdb -threads 4 -visualizations 0 -o p2rank_out
```

Use the AlphaFold profile:

```sh
taf-p2rank prank predict -f alphafold_model.cif -c alphafold -o alphafold_out
```

Run Fpocket and rescore its pockets:

```sh
taf-p2rank prank fpocket-rescore proteins.ds -fpocket_keep_output 0 -o fpocket_rescore_out
```

### Backend Usage and Capability Matrix

| Capability | Docker | Podman | Apptainer | Validation and boundary |
| --- | --- | --- | --- | --- |
| Standard CLI and bundled models | `TAFFISH_CONTAINER_BACKEND=docker taf-p2rank prank predict ...` | `TAFFISH_CONTAINER_BACKEND=podman taf-p2rank prank predict ...` | `TAFFISH_CONTAINER_BACKEND=apptainer taf-p2rank prank predict ...` | Exact normal/read-only-root smoke and native Linux wrapper paths passed for r3. |
| Optional writable chemcomp cache | `TAFFISH_P2RANK_CHEMCOMP_CACHE_PATH=/absolute/cache TAFFISH_CONTAINER_BACKEND=docker taf-p2rank ...` | Same with `podman` | Same with `apptainer` | `src/main.taf` emits an actual read-write bind to `/p2rank-cache`; the path must already exist and be writable. Docker runs as the invoking host UID/GID so cache files remain user-owned. |
| `linux/amd64` image | Native on amd64; app-encoded emulation on arm64 | Native on amd64; app-encoded emulation on arm64 | Native amd64 host required | Fpocket is the architecture-limiting component. Use Docker or Podman emulation on an arm64 host. |
| Writable executable temporary space | Standard container `/tmp` | Standard container `/tmp` | Standard SIF `/tmp` | Required for the chemcomp working copy and Java zstd native extraction; a site `noexec` policy on `/tmp` is incompatible. |

The Docker/Podman `--platform linux/amd64` requirement is encoded in
`src/main.taf`; users should not repeat it in global run arguments. Docker also
runs the container process as the invoking host UID/GID to avoid root-owned
files in persistent output and cache binds.

### Command Mode

Automatic command mode remains available for packaged executables, so a
non-option first token is interpreted as an executable name. Use the explicit
upstream executable for P2Rank subcommands, for example
`taf-p2rank prank predict ...`; bare `taf-p2rank predict ...` would look for a
separate executable named `predict` and is not a supported invocation.

Use `taf-p2rank -- -v` for an option-leading argument to the default command.
Use `taf-p2rank prank help` for explicit upstream help. The `--` separator
does not turn a P2Rank subcommand into a wrapper option.

### TAFFISH help

```sh
taf-p2rank-v2.5.1-r3 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/p2rank/2.5.1-r3/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| PDB/mmCIF/BCIF structure | Protein structure for prediction | `.gz` and `.zst` compressed inputs are supported upstream. |
| P2Rank dataset file | List of structures or prediction/protein pairs | See the upstream dataset-file-format manual. |
| Fpocket predictions | Existing pockets for rescoring | `fpocket-rescore` can create them with the bundled helper. |
| Custom config | P2Rank parameter overrides | Pass a file with `-c path/to/config.groovy`. |

### Output Notes

Prediction writes `*_predictions.csv` and `*_residues.csv`. Rescoring
writes `*_rescored.csv` and prediction-compatible pocket tables. Unless
`-visualizations 0` is used, P2Rank also writes visualization scripts and SAS
point data.

P2Rank writes to the `-o` directory. Keep that directory in the wrapper's
bound working directory so the result persists on the host.

## Technical Details

Release: [v2.5.1-r3](https://github.com/taffish/p2rank/tree/v2.5.1-r3) · [Package manifest](https://github.com/taffish/p2rank/blob/251e6f7d2dd3fa40b61346caf75e8112fea5263d/taffish.toml) · Image: `ghcr.io/taffish/p2rank:2.5.1-r3`

<details>
<summary>Package overview</summary>

`p2rank` packages P2Rank for TAFFISH.

Package identity:

- name: `p2rank`
- command: `taf-p2rank`
- kind: `tool`
- version: `2.5.1-r3`
- license: Apache-2.0
- upstream: <https://github.com/rdk/p2rank>

</details>

<details>
<summary>What This App Packages</summary>

P2Rank is a command-line program for predicting protein ligand-binding sites
from PDB, mmCIF, BinaryCIF, and compressed structure files. The default
upstream command is `prank`.

The image contains the upstream P2Rank 2.5.1 binary release, OpenJDK 17, all
models and configuration profiles shipped in that release, and Fpocket 4.2.3
for the upstream `prank fpocket-rescore` workflow.

</details>

<details>
<summary>Same-Upstream Backend Repair</summary>

Release `2.5.1-r3` is a same-upstream successor to the immutable
`2.5.1-r2` release. Release r2 fixed the original read-only-SIF failure: in
the r1 image, BioJava rejected
`/opt/p2rank/cache` because the image root was not writable, silently changed
its cache root to `/tmp`, and then tried to download common chemical
components. The old prediction smoke also lacked fail-fast shell semantics, so
a missing output could be hidden by its final cleanup command.

The container launcher copies the 56 reduced BioJava definitions from the
read-only image into a unique writable directory under `/tmp`, sets both the
environment variables and Java system properties to that directory, and then
executes the unmodified upstream launcher. The smoke paths now preserve command
status, assert non-empty outputs, reject download errors, and replay bounded
logs on failure.

Release r3 replaces r2's invalid-cache sentinel with a host-side wrapper
preflight. An explicit cache path is checked, physically resolved, and rejected
with exit 64 before Docker, Podman, or Apptainer starts; valid paths retain the
same narrow read-write bind and normal execution behavior.

</details>

<details>
<summary>Scope</summary>

This app supports:

- `prank predict` on individual structures and P2Rank dataset files.
- `prank rescore`, `fpocket-rescore`, `eval-predict`, and
  `eval-rescore`.
- The upstream `default`, `alphafold`, `default_rescore`,
  `rescore_2024`, and conservation-oriented profiles.
- Optional persistence of BioJava's on-demand chemical-component cache through
  an app-managed host bind.

This app does not:

- Package a desktop viewer. PyMOL and ChimeraX are optional upstream viewers
  for generated `.pml` and `.cxc` scripts.
- Package PrankWeb; that is a separate companion web service.
- Package P2Rank's source-training environment or provide a general interface
  for project-specific trained models.
- Replace the dedicated full `taf-fpocket` app.

</details>

<details>
<summary>Container Contents</summary>

- `prank`: app launcher followed by the unmodified P2Rank 2.5.1 launcher.
- `fpocket`: Fpocket 4.2.3 helper for `prank fpocket-rescore`.
- `java`: OpenJDK 17 runtime.
- `/opt/p2rank/models`: six upstream model directories plus score transforms.
- `/opt/p2rank/config`: upstream configuration profiles.
- `/opt/p2rank/cache/chemcomp`: 56 read-only reduced BioJava definitions.
- `taffish-p2rank-smoke`: packaging smoke helper used by the Index contract.

</details>

<details>
<summary>GUI and Companion Boundary</summary>

Official P2Rank documents optional PyMOL and ChimeraX viewers and the separate
PrankWeb companion. This app generates the upstream visualization scripts but
does not start a GUI, browser service, VNC/noVNC session, port, or long-running
helper. The GUI/service rules are therefore not part of this CLI release's
runtime surface; open generated scripts in a separately installed viewer, or
use PrankWeb independently.

</details>

<details>
<summary>Boundaries</summary>

The bundled Fpocket binary exists to satisfy P2Rank's documented
`fpocket-rescore` subprocess. Use `taf-fpocket` for the full Fpocket suite.

The image is declared only for `linux/amd64`. Docker and Podman arm64 hosts
can use the app-encoded amd64 emulation. Apptainer does not provide that
emulation contract, so an arm64 Apptainer host should use Docker/Podman instead.

</details>

<details>
<summary>Testing</summary>

Candidate image identity:

- `sha256:f50e1b469729566e70eab05ecf868ce529ef8979eeeffe5bb170941982d5fdd0`
- `linux/amd64`, 657,689,342 bytes
- Docker archive SHA256:
  `054d33fdfcab88c097db621a90588451607cb17846139c69b3b8278f7a5d3814`
- actual SIF SHA256:
  `5ec29a8d2e73d613d683a647d68e7c27be31fa8b93dad2507ddc1c0ab755b24a`
  (403,353,600 bytes)
- P2Rank content: about 293 MiB, including about 199 MiB models and 69 MiB jars
- OpenJDK runtime: about 184 MiB
- Fpocket runtime: about 1.8 MiB
- the r3 root-context build reused the fully audited r2 image content; no image
  layer or Dockerfile changed for this wrapper-only successor

Exact direct-smoke status for the final candidate:

- On native `x86_64` Linux as ordinary user `kyhan`, Docker 26.1.5 and Podman
  5.4.2 each passed normal 13/13 and read-only-root/non-root 13/13 matrices.
- An actual read-only Apptainer 1.5.3 SIF made from the same checked archive
  passed 13/13 in separate contained, clean-environment, network-none runs.
- The same Docker and Podman normal/read-only matrices also passed locally;
  the native Linux results, not arm64-host emulation, close the platform gate.
- Final real wrappers passed offline `predict` and `fpocket-rescore` on Docker,
  Podman, and Apptainer. Each actual host cache received exactly 56 bundled
  definitions including `chemcomp/PHE.cif.gz`; all final files were owned by
  the invoking user, and the Podman symlink resolved to its physical target.
- Missing and unsafe cache paths returned 64 before backend invocation for all
  three selectors. A fake-backend invocation marker remained absent.
- The GitHub Action remained byte-identical to a fresh TAFFISH 0.11.0 tool
  scaffold, SHA256
  `c1f2fa9d87561bb49447ce346dcb2d4d246fa0b1196d02eca10df6afbe5f12ca`.
- `taf publish --build --release --dry-run` returned `planned` after checking
  remote latest `v2.5.1-r2`; the r3 tag and GitHub Release are absent.
- Approved backend exception: none.

The smoke covers release identity, help, Fpocket linkage, offline prediction,
prediction outputs, and `fpocket-rescore`. It does not replace scientific
validation on production structures.

</details>

## Troubleshooting

- `PDB_CACHE_DIR is not a writable directory`: use the app-specific
  `TAFFISH_P2RANK_CHEMCOMP_CACHE_PATH` host variable and an existing writable
  directory; do not point Java directly at the read-only image cache.
- `Could not download ... chemcomp`: normal common-residue parsing should not
  emit this. For an uncommon ligand, allow network for one run with a persistent
  cache, or preserve the required definition before an offline run.
- Native library extraction failure under `/tmp`: remove a site `noexec`
  policy for this container or provide a backend configuration with writable,
  executable container temporary space.
- On arm64, use Docker or Podman so the app-encoded amd64 platform emulation is
  applied.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

TAFFISH app packaging: Apache-2.0.

P2Rank is MIT-licensed. Fpocket 4.2.3 is MIT-licensed, and the Qhull notice is
retained in the image.

Primary P2Rank citation:

Krivak R, Hoksza D. P2Rank: machine learning based tool for rapid and accurate
prediction of ligand binding sites from protein structure. Journal of
Cheminformatics. 2018;10:39. <https://doi.org/10.1186/s13321-018-0285-8>

When using `fpocket-rescore`, also cite Fpocket according to its upstream
guidance.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
