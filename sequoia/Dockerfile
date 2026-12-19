####################################################################
############ Standard Setup ########################################
FROM zlskidmore/r-bioc-cran:4.5.3

ARG DEBIAN_FRONTEND=noninteractive

ENV SEQUOIA_VERSION=29a62df263be2962db08d3511997d812cdeb6110 \
    TREEMUT_VERSION=701bc702c4c258939ba3f84ad6cacc1c1cbdd92c \
    MPBOOT_VERSION=1.2

###################################################################
########### Sequoia ###############################################

WORKDIR /tmp

# Install MPBoot from Bioconda (Linux AMD64)
RUN set -eux; \
    wget -qO mpboot.tar.bz2 https://conda.anaconda.org/bioconda/linux-64/mpboot-${MPBOOT_VERSION}-h503566f_0.tar.bz2; \
    echo "0bc6c6945e4f3743b978726eff0e875b4d7ffcba144aa91ecbcea88fee93b1e0  mpboot.tar.bz2" | sha256sum -c -; \
    tar -xjf mpboot.tar.bz2 -C /usr/local bin/mpboot bin/mpboot-avx; \
    rm mpboot.tar.bz2; \
    mpboot -h

# Install R dependencies
RUN Rscript -e 'install.packages(c("optparse", "ape", "seqinr", "VGAM"), repos="https://cloud.r-project.org", Ncpus=4)'
RUN set -eux; \
    wget -qO treemut.tar.gz https://codeload.github.com/NickWilliamsSanger/treemut/tar.gz/${TREEMUT_VERSION}; \
    R CMD INSTALL treemut.tar.gz; \
    rm treemut.tar.gz

# Expose the upstream script on PATH
RUN set -eux; \
    wget -qO build_phylogeny.R https://raw.githubusercontent.com/TimCoorens/Sequoia/${SEQUOIA_VERSION}/build_phylogeny.R; \
    echo "101eeb49de277cb8b1aed2a60f96872b9ae8059d3970a11a8c16f8373fa1eced  build_phylogeny.R" | sha256sum -c -; \
    sed -i '1i#!/usr/bin/env Rscript' build_phylogeny.R; \
    install build_phylogeny.R /usr/local/bin/; \
    rm build_phylogeny.R; \
    Rscript -e 'for (pkg in c("optparse","ggplot2","ape","seqinr","stringr","data.table","tidyr","dplyr","VGAM","MASS","devtools","Rsamtools","GenomicRanges","treemut")) library(pkg, character.only=TRUE)'; \
    build_phylogeny.R -h

WORKDIR /data
