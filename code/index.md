---
author: chris_bull
comments: false
date: 2015-12-17 07:35:12+00:00
layout: page
slug: code
title: code
---

Most of my work happens in the open on [GitHub](https://github.com/chrisb13), mostly in the [ACCESS-NRI](https://github.com/ACCESS-NRI) and [ACCESS Community Hub](https://github.com/ACCESS-Community-Hub) organisations (around 900 contributions in the past year).

## Community projects (contributors welcome!)

 * [Decoding ACCESS-OM3](https://decoding-access-om3.readthedocs.io/) ([GitHub](https://github.com/ACCESS-Community-Hub/decoding-om3)): an open-source project to fearlessly peer inside the ACCESS-OM3 ocean–sea ice model, from the theory to how it is implemented in MOM6. To get write access, [open an issue](https://github.com/ACCESS-Community-Hub/decoding-om3/issues/new).

 * [MOM6 idealised configurations](https://mom6-idealised-configs.readthedocs.io/) ([GitHub](https://github.com/ACCESS-Community-Hub/mom6-idealised-configs)): a community repository for using and sharing idealised MOM6 ocean model configurations.

## ACCESS-NRI

 * [access-om3-configs](https://github.com/ACCESS-NRI/access-om3-configs): ACCESS-OM3 MOM6-CICE6 ocean–sea ice model configurations (with optional WW3 waves and WOMBAT biogeochemistry).

 * [ACCESS-OM3](https://github.com/ACCESS-NRI/ACCESS-OM3): the ACCESS-OM3 model build (spack) configuration.

 * [access-om3-paper-1](https://github.com/ACCESS-Community-Hub/access-om3-paper-1) and [access-cm3-paper-1](https://github.com/ACCESS-Community-Hub/access-cm3-paper-1): open plotting notebooks and discussion for the ACCESS-OM3 and ACCESS-CM3 model description/evaluation papers.

 * [access-model-mkfigs](https://github.com/ACCESS-NRI/access-model-mkfigs): evaluation figure workflow tools for ACCESS model paper repositories.

## Older personal projects

The following is some code I've written or contributed to:

 * [mkmov](http://www.github.com/chrisb13/mkmov) is designed to make a movie from a NetCDF file or stitch together a series of *.png files. Interface is by command line and everything is done in one line! [Documentation is here](http://cbull.info/mkmov).

 * [eddytracking](http://www.github.com/chrisb13/eddytracking) is a  Chelton et al. (Prog. Ocean., 2011) style, eddy tracking package I contributed to. Originally written by [Eric Oliver](http://www.github.com/ecjoliver/eddytracking).
	
 * [MkPaper](http://www.github.com/chrisb13/mkpaper) creates a figure document in 3 + n lines of code, where n is the number of figures you have! Check out the blog post I wrote on it [here](http://cbull.info/python/python-package-mkpaper/).

 * [plthacks](http://www.github.com/chrisb13/plthacks) Plthacks is a Python package that wraps Matplotlib to make common (tedius) tasks faster, currently, it can create a grid of an arbitrary number of plots from an ordered dictionary, there's a blog post about it [here](http://cbull.info/python/superfast-griddedsubplots/).

 * [Imgtrkr](http://www.github.com/chrisb13/imgtrkr) Ever wondered which file produced that beautiful plot you're looking at? Have you spent an embarrasing amount of time looking for said script? Imgtrkr is a tiny python package that wraps the PIL python library so you can write useful metadata to your png files. (Personally, I write the file that created it, the time and the machine but it's whatever you like!) You can also pass a list of *.png files that imgtrkr has 'tagged' to the command line and it will print your metadata! There's a movie of how it all work [here](https://asciinema.org/a/9w3vq3y6ehmuyko60fsckcjna).
