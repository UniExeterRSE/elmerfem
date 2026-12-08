# Elmer FEM

![Elmer logo](pics/ElmerLogoPlain64x64.png)

This is the official source code repository for the Elmer FEM software suite.

Elmer is a tool for solving a large number of partial differential equations,
making it suitable for multiphysics problems. It includes models for
structural mechanics, fluid dynamics, heat transfer, electromagnetics and
more. Elmer can be used on systems ranging from personal computers to
massively parallel HPC platforms.

## UniExeterRSE fork

This fork is based on [ElmerCSC/elmerfem](https://github.com/ElmerCSC/elmerfem).
It has no significant code changes compared with upstream. We retain the fork
because its Git history records experiments in building and running Elmer on
Isambard3. The useful site-specific files and instructions from those
experiments are now maintained in the
[Swais2c repository](https://github.com/UniExeterRSE/Swais2c), including the
[ElmerIce on Isambard3 guide](https://github.com/UniExeterRSE/Swais2c/blob/main/Isambard3/elmerice/README.md).

[![Builds](https://github.com/ElmerCSC/elmerfem/actions/workflows/build.yaml/badge.svg)](https://github.com/ElmerCSC/elmerfem/actions/workflows/build.yaml)

[![GitHub stars](https://img.shields.io/github/stars/ElmerCSC/elmerfem.svg?style=social&label=Stars)](https://github.com/ElmerCSC/elmerfem)
[![GitHub watchers](https://img.shields.io/github/watchers/ElmerCSC/elmerfem.svg?style=social&label=Watch)](https://github.com/ElmerCSC/elmerfem)
[![GitHub forks](https://img.shields.io/github/forks/ElmerCSC/elmerfem.svg?style=social&label=Fork)](https://github.com/ElmerCSC/elmerfem)

[![GitHub contributors](https://img.shields.io/github/contributors/ElmerCSC/elmerfem.svg?style=flat)](https://github.com/ElmerCSC/elmerfem/graphs/contributors)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/ElmerCSC/elmerfem.svg?style=flat)](https://github.com/ElmerCSC/elmerfem/pulls)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](https://github.com/ElmerCSC/elmerfem/pulls)

[![GitHub last commit](https://img.shields.io/github/last-commit/ElmerCSC/elmerfem.svg?style=flat)](https://github.com/ElmerCSC/elmerfem/commits/devel)
[![GitHub issues](https://img.shields.io/github/issues-raw/ElmerCSC/elmerfem.svg?maxAge=25000)](https://github.com/ElmerCSC/elmerfem/issues)

[![SQAaaS silver badge achieved](https://img.shields.io/badge/sqaaas%20software-silver-lightgrey?style=flat)](https://api.eu.badgr.io/public/assertions/DMhrwLxzQI-DBp_D7n89OQ)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7892181.svg?style=social&label=Fork)](https://doi.org/10.5281/zenodo.7892181)

## Elmer homepages

- Official home at CSC: [www.csc.fi/elmer](http://www.csc.fi/elmer)
- Elmer community: [www.elmerfem.org](http://www.elmerfem.org/)
- Elmer/Ice community: [elmerice.elmerfem.org](http://elmerice.elmerfem.org)

## Direct links

- Pre-compiled builds:
  [WSL distribution](https://github.com/ElmerCSC/elmer-wsl),
  [Windows installers](http://www.nic.funet.fi/pub/sci/physics/elmer/bin/windows),
  [VirtualBox VM](http://www.nic.funet.fi/pub/sci/physics/elmer/bin/VirtualMachines/)
- Ubuntu Launchpad: [PPA](https://launchpad.net/~elmer-csc-ubuntu/+archive/ubuntu/elmer-csc-ppa)
- Compilation:
  [Linux/Ubuntu](https://github.com/ElmerCSC/elmerfem/blob/devel/compilation_instructions/Ubuntu.md),
  [Nix](https://github.com/ElmerCSC/elmerfem/blob/devel/compilation_instructions/nix.md),
  [Windows/msys2](https://github.com/ElmerCSC/elmerfem/blob/devel/compilation_instructions/Windows-msys2.md),
  [macOS](https://github.com/ElmerCSC/elmerfem/blob/devel/compilation_instructions/macOS.md)
- Docker:
  [GitHub Dockerfile](https://github.com/ElmerCSC/elmerfem/blob/devel/docker/elmer.dockerfile),
  [Docker Hub image](https://hub.docker.com/r/nwrichmond/elmerice/)
- Manuals and tutorials (about 900 pages):
  [PDF manuals](http://www.nic.funet.fi/pub/sci/physics/elmer/doc/)
- Licences:
  [GPL v2](https://www.gnu.org/licenses/gpl-2.0),
  [LGPL v2.1](https://www.gnu.org/licenses/lgpl-2.1),
  [Elmer licence policy](license_texts/ElmerLicensePolicy.md)
- References for citing Elmer: [White papers](https://research.csc.fi/web/elmer/white-papers)

## Discussion and media

- [Discussion forum](http://www.elmerfem.org/forum/), the preferred place for questions with a long history.
- [YouTube](https://www.youtube.com/user/elmerfem): webinars and animations.
- Elmer on Twitter:
  [@elmerfem](https://twitter.com/elmerfem),
  [@ElmerIce1](https://twitter.com/ElmerIce1)
- Elmer on LinkedIn: [group](https://www.linkedin.com/groups/3682354/)
- [Discord](https://discordapp.com/invite/NeZEBZn): general discussions about engineering software.
- Elmer on Reddit (low traffic, no support):
  [r/ElmerFEM](https://www.reddit.com/r/ElmerFEM/)
- [ElmerUpdates](https://postit.csc.fi/sympa/info/elmerupdates) mailing list.
