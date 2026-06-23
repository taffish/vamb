# vamb

`vamb` packages [Vamb](https://github.com/RasmussenLab/vamb) for TAFFISH.

Package identity:

- name: `vamb`
- command: `taf-vamb`
- kind: `tool`
- version: `5.0.4-r1`
- license: Apache-2.0 for TAFFISH packaging
- upstream: <https://github.com/RasmussenLab/vamb>

## What This App Packages

Vamb is a family of metagenomic binners that combines sequence composition and
abundance in variational autoencoder based models. The upstream package includes
the original Vamb binner, TaxVamb, Taxometer, AVAMB compatibility mode,
reclustering, and helper scripts for preparing concatenated FASTA and
abundance TSV inputs.

This TAFFISH image installs Vamb `5.0.4` from Bioconda, records the resolved
Conda package set, and copies the upstream `src/concatenate.py` and
`src/merge_aemb.py` helper scripts from the verified PyPI source distribution.

## Scope

This app supports:

- `vamb bin default` for the standard Vamb binner
- `vamb bin taxvamb` for taxonomy-aware binning
- `vamb taxometer` for refining taxonomy predictions
- `vamb bin avamb` for the upstream hidden/obsolete AVAMB compatibility mode
- `vamb recluster` for marker-guided reclustering
- helper commands `vamb-concatenate` and `vamb-merge-aemb`
- abundance input from TSV, NPZ, sorted BAM files, or a BAM directory as
  supported by upstream Vamb/pycoverm

This app does not:

- run assembly, read mapping, `strobealign --aemb`, `mmseqs taxonomy`,
  samtools preprocessing, or MAG quality assessment for the user
- bundle example data, taxonomy databases, MMseqs databases, or reference data
- provide a CUDA/GPU PyTorch runtime; the packaged image is CPU oriented
- claim native `linux/arm64` support
- expose `vamb taxonomy_benchmark`; that command is not present in the
  packaged Vamb `5.0.4` release CLI, although current development
  documentation may mention it

## Container Contents

- `vamb`: main upstream command
- `vamb-concatenate`: wrapper for upstream `src/concatenate.py`
- `vamb-merge-aemb`: wrapper for upstream `src/merge_aemb.py`
- Python runtime with Vamb, PyTorch, pycoverm, pyhmmer, pyrodigal, vambcore,
  NumPy, scikit-learn, networkx, dadaptation, loguru, and their dependencies

The file `/opt/vamb/share/doc/vamb/conda-packages.txt` records the exact Conda
package set resolved during image build. `/opt/vamb/share/doc/vamb/source.txt`
records the upstream tag, runtime source, PyPI source archive, and SHA256.

## Usage

Access upstream help:

```sh
taf-vamb -- --help
taf-vamb vamb bin default --help
taf-vamb vamb taxometer --help
taf-vamb vamb recluster --help
```

Run the standard Vamb binner with precomputed abundance:

```sh
taf-vamb vamb bin default \
  --outdir vambout \
  --fasta contigs.fna.gz \
  --abundance_tsv abundance.tsv \
  -p 8
```

Run TaxVamb with taxonomy:

```sh
taf-vamb vamb bin taxvamb \
  --outdir taxvambout \
  --fasta contigs.fna.gz \
  --abundance_tsv abundance.tsv \
  --taxonomy taxonomy.tsv \
  -p 8
```

Run Taxometer to refine taxonomy:

```sh
taf-vamb vamb taxometer \
  --outdir taxometerout \
  --fasta contigs.fna.gz \
  --abundance_tsv abundance.tsv \
  --taxonomy taxonomy.tsv
```

Prepare concatenated FASTA from per-sample assemblies:

```sh
taf-vamb vamb-concatenate contigs.fna.gz sample1/contigs.fasta sample2/contigs.fasta
```

Merge `strobealign --aemb` outputs:

```sh
taf-vamb vamb-merge-aemb aemb/ abundance.tsv
```

## Command Mode

TAFFISH tool apps normally support automatic command mode. For non-option
leading commands, `taf-vamb vamb ...` runs the `vamb` executable inside the
same container.

Use `taf-vamb -- --help` or `taf-vamb -- --version` when passing
option-leading arguments to the default upstream command.

Vamb itself has subcommands. Prefer:

```sh
taf-vamb vamb bin default ...
taf-vamb vamb bin taxvamb ...
taf-vamb vamb taxometer ...
taf-vamb vamb recluster ...
```

Do not write `taf-vamb bin default ...`; `bin` is not a container executable.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `--fasta` | contig catalogue FASTA | plain or gzipped; Vamb can serialize `composition.npz` |
| `--composition` | precomputed composition NPZ | reuse parsed composition |
| `--abundance_tsv` | precomputed abundance table | first column must be `contigname` |
| `--abundance` | precomputed abundance NPZ | reuse parsed abundance |
| `--bamdir`, `--bamfiles` | sorted BAM abundance input | BAMs must be sorted by reference |
| `--taxonomy` | taxonomy TSV | required for TaxVamb/Taxometer modes |
| `--markers`, `--hmm_path` | marker information | used by `vamb recluster` |
| `--latent_path`, `--clusters_path` | prior Vamb outputs | used by `vamb recluster` |

## Output Notes

Vamb creates the requested `--outdir` and refuses to overwrite an existing
directory. Typical outputs include parsed `composition.npz`, parsed
`abundance.npz`, latent/model artifacts depending on the command, `log.txt`,
and optional FASTA bins under `bins/` when `--minfasta` is used.

## Resources, Databases, and Platform

No production database is bundled. Vamb consumes user-provided contigs,
abundances, BAMs, and taxonomy annotations. Upstream workflows often use
SPAdes or another assembler, `strobealign --aemb` or BAM mapping, and
`mmseqs taxonomy` or another taxonomy workflow before running Vamb; those
tools are intentionally outside this app.

The image is declared as native `linux/amd64` only. `src/main.taf` requests
`--platform linux/amd64` for Docker and Podman, so Apple Silicon and other
arm64 hosts can still run it through container emulation when the backend
supports that mode.

The packaged runtime is CPU oriented. Upstream `--cuda` requires a CUDA-capable
PyTorch build, GPU hardware, and backend-specific GPU runtime options; use a
custom image for that path.

## Boundaries

The smoke test is intentionally small and offline. It validates the installed
Python modules, Vamb version/help, major command help, and the two packaged
helper workflows with tiny synthetic FASTA and `--aemb`-style TSV inputs. It
does not train a production VAE model, run TaxVamb on real taxonomy, run
marker-guided reclustering on realistic markers, benchmark bin quality, or
validate biological accuracy on real metagenomes.

`vamb-concatenate` and `vamb-merge-aemb` are convenience wrappers around
upstream helper scripts. They do not replace the upstream documentation for
input naming, binsplitting, reference hash checking, or taxonomy preparation.

## Troubleshooting

- If Vamb refuses an output directory, remove it or choose a new `--outdir`;
  upstream expects the directory not to exist.
- If reference hash checking fails, confirm FASTA identifiers match abundance
  and taxonomy identifiers. Use `--norefcheck` only when you know the order and
  contents are compatible.
- If `--cuda` fails, this image is expected to fail there because it is not a
  CUDA/GPU runtime.
- If running on an arm64 host, use Docker or Podman with amd64 emulation; this
  app is not published as native linux/arm64.

## Testing

The smoke test covers:

- Vamb `5.0.4` package identity and import of core Python dependencies
- upstream `vamb --version`, top-level help, `bin`, `bin default`, `bin taxvamb`,
  hidden `bin avamb`, `taxometer`, and `recluster` help
- helper command help for `vamb-concatenate` and `vamb-merge-aemb`
- tiny synthetic FASTA concatenation and `--aemb` abundance merge

It does not replace full scientific validation on production datasets.

## License and Citation

TAFFISH app packaging: Apache-2.0.

Vamb itself is distributed under the MIT license. Cite upstream Vamb according
to upstream guidance. Key upstream publications include:

- Vamb original binner: <https://doi.org/10.1038/s41587-020-00777-4>
- TaxVamb: <https://doi.org/10.1038/s41587-026-03098-0>
- Taxometer: <https://doi.org/10.1038/s41467-024-52771-y>
- AVAMB: <https://doi.org/10.1038/s42003-023-05452-3>
