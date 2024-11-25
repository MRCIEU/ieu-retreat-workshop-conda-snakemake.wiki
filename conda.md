# What is Conda?

Conda is an open-source tool for managing package repositories, package dependencies, and environments for all programming languages (e.g. Python, R, JavaScript, etc.)

## Package Repository and Package Dependency

A package is a collection of files and directories for a software product.

- **R:** ggplot2, MASS

- **Python:** Pandas, Matplotlib, Scikit-Learn

A packcage repository is a collection of packages that are stored and organised in a centralised location, making it easier for users to access, download, and install them.

- **R:** CRAN (The Comperhensive R Archieve Network)

- **Python:** PyPI (Python Package Index)

A package dependency is a relationship where one package requires other packages to function properly.

For example, `ggplot2` depends on other packages, such as `scales`, `rlang`, and `grid`. These dependencies are automatically installed when you install ggplot2.

Checking dependencies of `ggplot2`:
```
packageDescription("ggplot2")$Imports
```
Output:
```
Imports:
    digest,
    glue,
    grid,
    gtable,
    isoband,
    MASS,
    mgcv,
    rlang,
    scales,
    stats,
    utils
```

Same for the Python, package `pandas` requires `numpy`, `python-dateutil`, `matplotlib`, etc.

## Enviroment

An environment is a specific setup or workspace that includes the packages, dependecies, and configurations needed to run the code. It ensures that applications and scripts run with the requires software and dependecies, isolated from other projects or systems.

# Why do we need it?

**1. Isolation**

- Prevents conflicts between projects using different library versions

- Keeps global system configurations separate from project-specific settings

**2. Reproducibility**

- Ensures that the code runs consistently across systems by replicating the same environment

**3. Ease of Collaboration**

- Developers can share environment configurations (e.g. `environment.yml`) to ensure everyone works in the same setup.

## Good practice:

- Creating separate environments for various projects

- Save the `environment.yml` after finishing the project

# How does Conda Enviroment work?

`environment.yml`: a configuration file used by Conda.
```
name: ieu-conda-snakemake-practice
channels:
  - conda-forge
  - defaults
  - bioconda
dependencies:
  - python
  - bioconda::snakemake
  - r
  - r-tidyverse
  - graphviz
```

## Conda Channels and Pre-Built Binaries

Conda channels are sources (repositories) where Conda retrieves packages. Channels provide pre-built binaries for packages, ensuring compatibility and faster installation.

**Pre-built Binaries:** Pre-compiled versions of libraries, ready for installation. It can avoid compiling source code, saving time and complexity.

The order of the channels is the order Conda will use to search for packages.

- `conda-forge`: A community-maintained repository with up-to-date and optimized packages.

- `defaults`: The default Conda repository provided by Anaconda or Miniconda.

- `bioconda`: A specialized repository for bioinformatics tools and software.

## Dependecies

This section lists the software and libraries to be installed in the environment.

- Install Python

- Installs the `snakemake` package from the `Bioconda` channel

- Install R

- Install the Tidyverse collection of R packages, including `ggplot2`, `dplyr`, and more

- Install `Graphviz` for visualisation

## Conda Environment Filetree Structure

When you create a Conda environment, it generates a structured directory containing the environment's Python installation, packages, and metadata.

```
<conda_root>/envs/myenv/
├── bin/                # Executables (e.g., python, pip, conda)
│   ├── python          # Python executable
│   ├── pip             # Pip executable
│   └── conda           # Conda executable for this environment
├── include/            # C header files for compiled extensions
├── lib/                # Libraries (e.g., numpy, pandas)
│   └── python3.9/      # Python version-specific libraries
│       └── site-packages/
│           ├── numpy/      # NumPy package
│           ├── pandas/     # Pandas package
│           ├── matplotlib/ # Matplotlib package
│           └── pip/        # Pip metadata for pip-installed packages
├── share/              # Shared data (e.g., documentation, configs)
└── conda-meta/         # Metadata about installed packages
    ├── numpy-1.21.2.json    # Metadata for numpy
    ├── pandas-1.3.3.json    # Metadata for pandas
    ├── python-3.9.json      # Metadata for Python
    └── ...                  # Metadata for other dependencies
```
**Some important directories:**

- `bin/` (Linux/Mac) or `Scripts/` (Windows):

    Contains executables like python and pip for the environment.

- `lib/`:

    Contains shared libraries and compiled binaries.

- `site-packages/`:

    Location for packages installed via Conda or pip

## Lifecycle of a Conda Environment

**1. Environment Creation**

**2. Package Installation**

**3. Activation**

**4. Environment Removal**

# Conda commands

Open the terminal (MacOS and Linux) or Anaconda Prompt (Windows) to verify Conda is installed and running correctly:

```
conda --version
```

Check exisiting environments:

```
conda env list
```

Create the environment with `environment.yml` file.

Go to the idreatory containing the `environment.yml` using `cd directory`, and run:

```
conda env create -f environment.yml
```

Or:

```
conda create --name $environment_name$
```

if you don't have a environment configuration file.

Once created, activate the enviroment:

```
conda activate ieu-conda-snakemake-practice
```

List installed packages:

```
conda list
```

Install package:

```
conda install $package_name$
```

For example, `conda install `.

If you cannot find a package in the `default` channel, you can try to find another channel, such as `conda-forge`:
```
conda install -c conda-forge $package_name$
```

Once you finish working or want to switch to another environment, deactivate current environment:

```
conda deactivate
```

Export the enviroment:

```
conda env export > environment.yml
```

# Reference

[What is Anaconda?](https://freelearning.anaconda.cloud/get-started-with-anaconda)

[Install Conda](https://docs.conda.io/projects/conda/en/latest/index.html)

[Conda command cheatsheet](https://freelearning.anaconda.cloud/get-started-with-anaconda/18574) 


