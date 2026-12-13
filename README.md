# Writing about Music 
# at Bryn Mawr, Haverford, and Swarthmore Colleges

Last Revised:  December 2026

> This guide is also published as a website: <https://richardfreedman.github.io/music_style_guide/>

### Introduction 

This is a style guide for formal writing in Tri-Co music courses. It is based on the following two sources, which you can access via Tripod, the Tri-College Library catalog, from [tripod.brynmawr.edu](https://tripod.brynmawr.edu/discovery/search?vid=01TRI_INST:BMC), from [tripod.haverford.edu](https://tripod.haverford.edu/discovery/search?vid=01TRI_INST:HC), or from [tripod.swarthmore.edu](https://tripod.swarthmore.edu/discovery/search?vid=01TRI_INST:SC) for further guidance. 

Also see:

* Holoman, D. Kern. 2014. _Writing about Music: A Style Sheet_, 3rd ed. Oakland: University of California Press.

* University of Chicago Press. 2017.  _The Chicago Manual of Style Online_, 17th ed. Chicago: University of Chicago Press.  Visit the guide online (from any campus network):  [https://www.chicagomanualofstyle.org/home.html](https://www.chicagomanualofstyle.org/home.html)

In particular [Visit the Author-Date examples from the CMS](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-2.html), which is the standard to be used for references to books, scores, journal articles, etc.

-----

### Contents of This Guide

- [Referring to Musical Works](docs/sections/1_works.md)
- [Terminology, Hyphens and Dashes](docs/sections/2_terms.md)
- [Writing About the Past](docs/sections/3_past.md)
- [Citing Sources](docs/sections/4_citing_sources.md)
- [Examples and Fair Use](docs/sections/5_examples_intro.md)
- [Score Examples](docs/sections/6_score_example.md)
- [Audio Examples](docs/sections/7_audio_example.md)
- [Video Examples](docs/sections/8_video_example.md)
- [Figures, Diagrams, and Images](docs/sections/9_figures_diagrams_images.md)
- [Making Audio and Video Examples with Hijack, Fission, and Camtasia](docs/sections/10_audio_video_tech_guide.md)
- [Jupyter Notebook Style Guide (Music 255)](docs/sections/11_jupyter_notebook_style_guide.md)

-----

### Building the website locally

The site is built with [MkDocs](https://www.mkdocs.org/) and the Material theme. Content lives in `docs/`; navigation is set in `mkdocs.yml`. Every push to `main` rebuilds and publishes the site automatically via GitHub Actions (`.github/workflows/deploy-docs.yml`).

```bash
conda create -n styleguide python=3.12 -y
conda activate styleguide
pip install -r docs/requirements.txt
mkdocs serve      # preview at http://127.0.0.1:8000
```
