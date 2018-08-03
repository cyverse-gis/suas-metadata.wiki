# HPC On Demand

The University of Arizona has an [On Demand](https://docs.hpc.arizona.edu/display/UAHPC/Quick+Start) feature for requesting nodes and starting Jupyter Notebooks.

## Python Scripting from within the Agisoft Photoscan GUI

[Agisoft supports Python scripting](https://github.com/agisoft-llc/photoscan-scripts) within an instance of Photoscan.

You can work on these scripts by starting an instance of [Photoscan using TurboVNC](https://github.com/cyverse-gis/suas-metadata/wiki/Launching-Photoscan-Pro-on-UA-HPC).

## Jupyter Notebook-based processing

I can execute pre-written Python scripts which call the Photoscan executable from a Jupyter notebook.

Python scripts need to be in the Photoscan home e.g. `~/photoscan-pro/scripts` directory 

I do this individually in notebook cells which call Bash using the `!` at the start of each line for Python notebooks:

```
!~/photoscan-pro/photoscan.sh -r ~/photoscan-pro/scripts/do_the_thing.py
```

## Batch processing 

To run very large jobs, I want to submit each process step to a different node on the HPC. This requires a specific job submission `.sh` file or system `qsub` command.
