[![Snakemake](https://img.shields.io/badge/snakemake-≥8.16.0-brightgreen.svg)](https://snakemake.github.io)
![release](https://img.shields.io/github/v/release/sebastian-gregoricchio/CUTEmake)
[![license](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://sebastian-gregoricchio.github.io/CUTEmake/LICENSE.md/LICENSE)
[![forks](https://img.shields.io/github/forks/sebastian-gregoricchio/CUTEmake?style=social)](https://github.com/sebastian-gregoricchio/CUTEmake/fork)
<!-- ![update](https://badges.pufler.dev/updated/sebastian-gregoricchio/CUTEmake)
![visits](https://badges.pufler.dev/visits/sebastian-gregoricchio/CUTEmake)
![downloads](https://img.shields.io/github/downloads/sebastian-gregoricchio/CUTEmake/total.svg)--->

Welcome to the Wiki documentation of the `CUTEmake` pipeline! [<img src="https://raw.githubusercontent.com/sebastian-gregoricchio/CUTEmake/main/resources/CUTEmake_logo.svg" align="right" height = 300/>](https://sebastian-gregoricchio.github.io/CUTEmake)

`CUTEmake` is a snake**make** pipeline for the analyses of **C**UT**&T**ag data. It is composed by two workflows: a first one that maps paired-end fastq files onto a reference genome, and a second one that takes the resulting bam files and performs reads shifting, signal normalization, peak calling and quality controls. Normalization can be performed without any spike-in, either by genome coverage (RPGC) or by the greenlist approach, while peaks are called in parallel by two different tools (`MACS3` and `GoPeaks`) so that the user can compare the two peak sets.

1. [Introduction](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/01.-Introduction)
2. [Installation and dependencies](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/02.-Installation-and-dependencies)
3. [Reads mapping](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/03.-Reads-mapping)
4. [Sample configuration table](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/04.-Sample-configuration-table)
5. [Basic analyses](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/05.-Basic-analyses)
6. [Signal normalization](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/06.-Signal-normalization)
7. [Peak calling](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/07.-Peak-calling)
8. [Quality controls](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/08.-Quality-controls)
9. [Example for testing](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/09.-Example-for-testing)
10. [Troubleshooting](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/10.-Troubleshooting)
11. [Package info and releases](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/11.-Package-info-and-releases)
12. [Citations](https://github.com/sebastian-gregoricchio/CUTEmake/wiki/12.-Citations)
