# What is Conda?

Conda is an open-source tool for managing package repositories, package dependencies, and enviroments for all programming languages (e.g. Python, R, JavaScript, etc.)

## Package Repsitory and Package Dependency

Package is collection of files and directories for a software product.

**R:** ggplot2, MASS

**Python:** Pandas, Matplotlib, Scikit-Learn

Packcage repository is a collection of packages that are stored and organised in a centralised location, making it easier for user s to access, download, and install them.

**R:** CRAN

**Python:** PyPI

A package dependeny is a relationship where one package requires other packages to function properly.

For example, `ggplot2` depends on other packages, such as `scales`, `rlang`, and `grid`. These dependecies are automaticaaly installed when you install ggplot2.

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

Same for the Python, package `pandas` requires `numpy`, `pytho-dateutil`, `matplotlib`, etc.

## Enviroment

An environment is a specific setup or workspace that includes the packages, dependecies, and configurations needed to run the code. It ensures that applications and scripts run with the requires software and dependecies, isolated from other projects or systems.



# Why do we need it?

# How does Conda Enviroment work?

## Conda Channels

## Pre-Built Packages

## Conda Enviroment Filetree Structure

## Lifecycle of a Conda Enviroment


# Conda commands

Creating environment from `environment.yml`:

```

```

