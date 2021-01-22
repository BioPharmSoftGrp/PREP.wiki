# Automatic Build Cache

## Overview

Whenever code is pushed to `dev` or `master`, GitHub actions automatically build the package and push copies of the .tar.gz files to the `autobuild` branch. 

These actions are easy to set up for other repos using the Step-by-Step instructions below. The `autobuild` branch is set up using `git worktree` so that it contains only the .tar.gz build files. Builds from pushes to master are saved in the root directory, while pushes to `dev` are saved in `\dev`. 

Note that the .tar.gz files are named using the package name and version from the DESCRIPTION file. So if multiple pushes are made without changing the version, duplicate .tar.gz files are created. Those duplicates are disregarded for the `master` branch, but are used to overwrite existing files in `autobuild` for the `dev` branch.  

## Step-by-Step

This automated cache can be set up for any R package hosted on GitHub. We may eventually automate this with an R helper function (like [`usethis::use_github_actions()`](https://usethis.r-lib.org/reference/github_actions.html)), but for now you can set up a build cache from the command line using these steps:

1. Open `terminal` (or your command line utility of choice) and navigate to the root directory for your package. 
2. Create a new clean branch (e.g. `git checkout -b implement-autobuild`). 
3. Run `git status` and make sure all code is committed!
4. Initialize the new `autobuild` branch with it's own (empty) file tree with the commands below. This is where the .tar.gz files will love. See [this article](http://sangsoonam.github.io/2019/02/08/using-git-worktree-to-deploy-github-pages.html) for more details of a similar application. Use the following commands:
    - `git checkout --orphan autobuild`
    - delete all files in the directory with `git reset --hard`  and/or `rm -r *`
    - `git commit --allow-empty -m "Init autobuild"`
    - `git push --set-upstream origin autobuild`
5. Switch back to your previous branch
    - `git checkout -b implement-autobuild`
6. Mount the branch in to a subdirectory using `git worktree` (make sure the subdirectory is empty first!).
    - `rm -rf build`
    - `git worktree add build autobuild`
7. Add your new subdirectory to `.gitignore`
    - `echo "build" >> .gitignore`
8. Now we set up the GitHub automation. If this is the first GitHub workflow for the package, create the following directories: 
    - `mkdir .github`
    - `mkdir .github/workflows`
9. Download the GitHub action YAML files from PREP to your repo with the following commands: 
    - `curl -X GET "https://raw.githubusercontent.com/BioPharmSoftGrp/PREP/master/.github/workflows/R-build-dev.yaml" > "./.github/workflows/R-build-dev.yaml"`
    - `curl -X GET "https://raw.githubusercontent.com/BioPharmSoftGrp/PREP/master/.github/workflows/R-build-master.yaml" > "./.github/workflows/R-build-master.yaml"`
10. Commit and push the code to your new branch
    - `git add -A`
    - `git commit -a -m "set up autobuild for GitHub actions`
    - `git push --set-uptream origin implement-autobuild` 
11. Set up a PR on github to merge the branch in to dev. Once the PR is merged, the GitHub actions should run automatically whenever code is pushed to `dev` or `master`. 




