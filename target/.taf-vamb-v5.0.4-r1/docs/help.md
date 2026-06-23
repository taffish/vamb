vamb 5.0.4-r1

Purpose:
  Package Vamb for TAFFISH. Vamb performs metagenomic binning from contig
  k-mer composition and abundance, with Vamb, TaxVamb, Taxometer, AVAMB
  compatibility, and reclustering command modes.

Usage:
  taf-vamb -- --help
  taf-vamb -- --version
  taf-vamb vamb bin default --outdir vambout --fasta contigs.fna.gz --abundance_tsv abundance.tsv
  taf-vamb vamb bin taxvamb --outdir taxvambout --fasta contigs.fna.gz --abundance_tsv abundance.tsv --taxonomy taxonomy.tsv
  taf-vamb vamb taxometer --outdir taxometerout --fasta contigs.fna.gz --abundance_tsv abundance.tsv --taxonomy taxonomy.tsv
  taf-vamb vamb-concatenate --nozip contigs.fa sample1.fa sample2.fa
  taf-vamb vamb-merge-aemb aemb/ abundance.tsv

Packaged commands:
  vamb              Main upstream CLI with bin, taxometer, recluster, and
                    hidden upstream avamb modes.
  vamb-concatenate  Helper wrapper for upstream src/concatenate.py.
  vamb-merge-aemb   Helper wrapper for upstream src/merge_aemb.py.
  python            Python runtime containing Vamb, PyTorch, pycoverm,
                    pyhmmer, pyrodigal, vambcore, and ML dependencies.

Upstream help and version:
  taf-vamb -- --version
  taf-vamb -- --help
  taf-vamb vamb bin --help
  taf-vamb vamb bin default --help
  taf-vamb vamb bin taxvamb --help
  taf-vamb vamb taxometer --help
  taf-vamb vamb recluster --help
  taf-vamb vamb bin avamb --help

Inputs:
  FASTA catalogue     --fasta contigs.fna[.gz] or --composition composition.npz
  Abundance table     --abundance_tsv abundance.tsv or --abundance abundance.npz
  BAM abundance       --bamdir sorted_bams/ or --bamfiles sample.bam ...
  Taxonomy TSV        --taxonomy taxonomy.tsv for TaxVamb/Taxometer modes
  Marker data         --markers markers.npz or --hmm_path markers.hmm for recluster
  Reclustering files  --latent_path latent.npz and --clusters_path clusters.tsv

Key outputs:
  Output directory    Vamb creates --outdir and refuses an existing directory.
  composition.npz     Serialized parsed contig composition.
  abundance.npz       Serialized parsed abundance data.
  bins/               FASTA bins when --minfasta is requested.
  log.txt             Runtime log in the output directory.

Platform and resources:
  This image is packaged and validated as linux/amd64. Docker and Podman runs
  request linux/amd64 automatically from the TAFFISH wrapper.
  Vamb uses PyTorch and may need substantial CPU, RAM, and temporary storage
  for real metagenomes. This image is a CPU runtime; --cuda requires a custom
  CUDA-capable PyTorch/GPU image.

Boundaries:
  Assemblers, read mappers, samtools pipelines, mmseqs taxonomy workflows, and
  biological postprocessing are not bundled. Prepare contigs, abundance, and
  taxonomy inputs explicitly before running Vamb.
  taxonomy_benchmark is not part of the packaged Vamb 5.0.4 release CLI.
  The smoke test checks CLI/import/helper functionality with tiny synthetic
  data. It does not train a production neural model or benchmark bin quality.

Detailed documentation:
  https://vamb.readthedocs.io/en/latest/
  https://github.com/RasmussenLab/vamb

Wrapper options:
  taf-vamb --help       Show this TAFFISH help.
  taf-vamb --version    Show TAFFISH wrapper version.
  taf-vamb --compile    Compile the TAFFISH wrapper.
  taf-vamb -- --help    Pass option-leading arguments to the default vamb command.

Notes:
  Because this is a command-mode tool app, use "taf-vamb vamb bin default ..."
  for Vamb subcommands. A bare "taf-vamb bin default ..." asks TAFFISH to run
  a container executable named "bin".
