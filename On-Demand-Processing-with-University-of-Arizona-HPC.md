# HPC On Demand

The University of Arizona has an [On Demand](https://docs.hpc.arizona.edu/display/UAHPC/Quick+Start) feature for requesting nodes and starting Jupyter Notebooks.

## Python Scripting from within the Agisoft Photoscan GUI

[Agisoft supports Python scripting](https://github.com/agisoft-llc/photoscan-scripts) within an instance of Photoscan.

You can work on these scripts by starting an instance of [Photoscan using TurboVNC](https://github.com/cyverse-gis/suas-metadata/wiki/Launching-Photoscan-Pro-on-UA-HPC).

## Jupyter Notebook-based processing

On Demand, I can execute pre-written Python scripts which call Photoscan from a Jupyter notebook. 

I do this individually in notebook cells which call Bash using the `!` at the start of each line for Python notebooks:

```
!~/photoscan-pro/photoscan.sh -r ~/photoscan-scripts/script.py
```

