# GDAA 2000 – Data Mining Fundamentals (Winter 2027)

Course files for GDAA 2000 in the Geospatial Data Analytics program, Centre of Geographic Sciences (COGS), NSCC. This repository holds the course environment file, the figures used in the course notebooks, and a few small data files that the notebooks read by URL. Notebooks, labs and other course material are posted on Brightspace.

## Setting up the course environment

All Python work in this course runs in one conda environment called `gdaa2000`. It's separate from ArcGIS Pro's own Python environment, so a broken install never breaks Pro.

1. **Install Miniforge** from <https://conda-forge.org/download/>. On that page, find the **Windows** box (outlined in red below) and click **x86_64** to download the installer. Run it, install it just for you, and accept the defaults.

   <img src="figures/miniforge_download.png" alt="The conda-forge download page, with the Windows x86_64 installer outlined in red" width="480">

2. **Make your course project folder**, for example `C:\gdaa2000_w27\`, outside OneDrive. Put [`environment.yml`](environment.yml) in it.
3. **Open Miniforge Prompt**, move into the folder and build the environment:

   ```
   cd C:\gdaa2000_w27
   conda env create -f environment.yml
   conda activate gdaa2000
   ```

   The first build downloads a lot of packages and can take several minutes.
4. **Set up VS Code**: install the *Python* and *Jupyter* extensions from Microsoft. Open your course folder (*File > Open Folder*), open a notebook and pick the **gdaa2000** kernel in the top right corner.

### When the environment file changes

If a new version of `environment.yml` is posted, replace your copy and run:

```
conda activate gdaa2000
conda env update -f environment.yml --prune
```

## Project folder

```
C:\gdaa2000_w27\
  .here              empty file that marks the project root
  environment.yml
  data\              raw data, exactly as downloaded
  data\processed\    everything your code writes
  notebooks\
  scripts\           Python modules the notebooks import
```

Notebooks use project-relative paths with `here()` from pyprojroot, so they run the same on any computer. The empty `.here` file tells `here()` where the project starts.

## Figures and data in this repository

- `figures/`: images embedded in the course notebooks.
- `hosted/`: small data files the notebooks read directly from GitHub.
