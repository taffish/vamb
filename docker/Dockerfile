FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG VAMB_VERSION=5.0.4
ARG VAMB_SDIST_SHA256=b7980c607c97c8589160719a301dcd060b18d1a9605af3acb8348ec246969cb0
ARG VAMB_SDIST_URL=https://files.pythonhosted.org/packages/source/v/vamb/vamb-5.0.4.tar.gz

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            curl \
            findutils \
            grep \
            gzip \
            libx11-6 \
            sed \
            tar; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      pip \
      "vamb=${VAMB_VERSION}" \
 && micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}

USER root

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    mkdir -p \
      /opt/vamb/share/doc/vamb \
      /opt/vamb/share/licenses/vamb \
      /opt/vamb/share/scripts \
      /opt/vamb/share/testdata; \
    curl -fsSL "${VAMB_SDIST_URL}" -o /tmp/vamb.tar.gz; \
    echo "${VAMB_SDIST_SHA256}  /tmp/vamb.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/vamb-src; \
    tar -xzf /tmp/vamb.tar.gz -C /tmp/vamb-src --strip-components=1; \
    cp /tmp/vamb-src/LICENSE /opt/vamb/share/licenses/vamb/LICENSE; \
    cp /tmp/vamb-src/src/concatenate.py /opt/vamb/share/scripts/concatenate.py; \
    cp /tmp/vamb-src/src/merge_aemb.py /opt/vamb/share/scripts/merge_aemb.py; \
    chmod 0644 /opt/vamb/share/scripts/concatenate.py /opt/vamb/share/scripts/merge_aemb.py; \
    micromamba list -n base > /opt/vamb/share/doc/vamb/conda-packages.txt; \
    python -m pip freeze > /opt/vamb/share/doc/vamb/pip-freeze.txt; \
    { \
      printf "upstream_repo=https://github.com/RasmussenLab/vamb\n"; \
      printf "upstream_tag=v%s\n" "${VAMB_VERSION}"; \
      printf "runtime_source=bioconda::vamb=%s\n" "${VAMB_VERSION}"; \
      printf "helper_source=pypi::vamb==%s\n" "${VAMB_VERSION}"; \
      printf "helper_sdist_sha256=%s\n" "${VAMB_SDIST_SHA256}"; \
      printf "platform_note=This TAFFISH build is validated as linux/amd64 only.\n"; \
    } > /opt/vamb/share/doc/vamb/source.txt; \
    rm -rf /opt/conda/pkgs; \
    rm -rf /tmp/vamb.tar.gz /tmp/vamb-src

RUN set -eux; \
    ln -sf /opt/conda/bin/vamb /usr/local/bin/vamb; \
    ln -sf /opt/conda/bin/python /usr/local/bin/python; \
    ln -sf /opt/conda/bin/python3 /usr/local/bin/python3

RUN cat > /usr/local/bin/vamb-concatenate <<'EOF'
#!/bin/sh
exec python /opt/vamb/share/scripts/concatenate.py "$@"
EOF

RUN cat > /usr/local/bin/vamb-merge-aemb <<'EOF'
#!/bin/sh
exec python /opt/vamb/share/scripts/merge_aemb.py "$@"
EOF

RUN cat > /opt/vamb/share/testdata/vamb-smoke-helpers.sh <<'EOF'
#!/bin/sh
set -eu

tmp="${1:-/tmp/taf-vamb-helpers-$$}"
rm -rf "$tmp"
mkdir -p "$tmp/aemb"
cd "$tmp"

seq1="$(printf 'ACGT%.0s' $(seq 1 90))"
seq2="$(printf 'TGCA%.0s' $(seq 1 90))"
seq3="$(printf 'GATTACA%.0s' $(seq 1 52))"
seq4="$(printf 'CTAG%.0s' $(seq 1 90))"

cat > sample1.fa <<FASTA
>contig1
${seq1}
>contig2
${seq2}
FASTA

cat > sample2.fa <<FASTA
>contig3
${seq3}
>contig4
${seq4}
FASTA

vamb-concatenate --nozip -m 250 combined.fa sample1.fa sample2.fa
test -s combined.fa
grep -c '^>' combined.fa | grep -Fx '4' >/dev/null

cat > aemb/sampleA <<'AEMB'
S1Ccontig1	1.5
S1Ccontig2	2.0
AEMB

cat > aemb/sampleB <<'AEMB'
S1Ccontig1	3.25
S1Ccontig2	0.75
AEMB

vamb-merge-aemb aemb abundance.tsv
test -s abundance.tsv
head -n 1 abundance.tsv | grep -F 'contigname' >/dev/null
grep -F 'S1Ccontig1' abundance.tsv >/dev/null
grep -F 'sampleA' abundance.tsv >/dev/null
grep -F 'sampleB' abundance.tsv >/dev/null

rm -rf "$tmp"
EOF

RUN set -eux; \
    chmod 0755 /usr/local/bin/vamb-concatenate /usr/local/bin/vamb-merge-aemb /opt/vamb/share/testdata/vamb-smoke-helpers.sh; \
    python -c 'import importlib.metadata as md; import vamb, torch, pycoverm, pyhmmer, pyrodigal, vambcore, networkx, sklearn, dadaptation, loguru; assert md.version("vamb") == "5.0.4"; print(md.version("vamb"))' | grep -Fx "${VAMB_VERSION}" >/dev/null; \
    vamb --version 2>&1 | grep -F "${VAMB_VERSION}" >/dev/null; \
    vamb --help 2>&1 | grep -F "bin" >/dev/null; \
    vamb bin --help 2>&1 | grep -F "default" >/dev/null; \
    vamb bin default --help 2>&1 | grep -F -- "--abundance_tsv" >/dev/null; \
    vamb bin taxvamb --help 2>&1 | grep -F -- "--taxonomy" >/dev/null; \
    vamb bin avamb --help 2>&1 | grep -F -- "--abundance_tsv" >/dev/null; \
    vamb taxometer --help 2>&1 | grep -F -- "--taxonomy" >/dev/null; \
    vamb recluster --help 2>&1 | grep -F -- "--latent_path" >/dev/null; \
    vamb-concatenate --help 2>&1 | grep -F "Creates the input FASTA file" >/dev/null; \
    vamb-merge-aemb --help 2>&1 | grep -F "Merge output files" >/dev/null; \
    /opt/vamb/share/testdata/vamb-smoke-helpers.sh /tmp/vamb-build-helpers; \
    { LD_LIBRARY_PATH=/opt/conda/lib:${LD_LIBRARY_PATH:-} find /opt/conda/lib -type f -name '*.so*' -print0 | xargs -0 -r ldd > /tmp/vamb-ldd.txt; } || true; \
    if grep -F "not found" /tmp/vamb-ldd.txt; then exit 1; fi

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=vamb
