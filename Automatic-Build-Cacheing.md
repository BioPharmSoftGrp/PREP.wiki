# Automatic Build Cache

## Overview

Whenever code is pushed to `dev` or `master`, GitHub actions automatically build the package and push copies of the .tar.gz files to the `autobuild` branch. 

These actions are easy to set up for other repos using the Step-by-Step instructions below. The `autobuild` branch is set up using `git worktree` so that it contains only the .tar.gz build files. Builds from pushes to master are saved in the root directory, while pushes to `dev` are saved in `\dev`. 

Note that the .tar.gz files are named using the package name and version from the DESCRIPTION file. So if multiple pushes are made without changing the version, duplicate .tar.gz files are created. 

## Step-by-Step