# Automatic Build Cache

## Overview

Whenever code is pushed to `dev` or `master`, GitHub actions automatically build the package and push copies of the .tar.gz files to the `autobuild` branch. 

These actions are easy to set up for other repos using the Step-by-Step instructions below. The `autobuild` branch is set up using `git worktree` so that it contains only the .tar.gz build files. Builds from pushes to master are saved in the root directory, while pushes to `dev` are saved in `\dev`. 

Note that the .tar.gz files are named using the package name and version from the DESCRIPTION file. So if multiple pushes are made without changing the version, duplicate .tar.gz files are created. Those duplicates are disregarded for the `master` branch, but are used to overwrite existing files in `autobuild` for the `dev` branch.  

This automated cache can be set up for any R package hosted on GitHub. We may eventually automate this with an R helper function (like [`usethis::use_github_actions()`](https://usethis.r-lib.org/reference/github_actions.html)), but for now you can set up a build cache from the command line using the steps below. Scroll to Appendix 2 for a set-up script with no additional details

## Set Step-by-Step

1. Open `terminal` (or your command line utility of choice) and navigate to the root directory for your package. 
2. Create a new clean branch (e.g. `git checkout -b implement-autobuild`). 
3. Run `git status` and make sure all code is committed!
4. Initialize the new `autobuild` branch with it's own (empty) file tree with the commands below. This is where the .tar.gz files will love. See [this article](http://sangsoonam.github.io/2019/02/08/using-git-worktree-to-deploy-github-pages.html) for more details of a similar application. Use the following commands:
    - `git checkout --orphan autobuild`
    - delete all files in the directory with `git reset --hard`  and/or `rm -r *`
    - `git commit --allow-empty -m "Init autobuild"`
    - `git push --set-upstream origin autobuild`
5. Switch back to your previous branch
    - `git checkout implement-autobuild`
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
10. Confirm that the files were created as expected in the `/.github/workflows/` folder and that the default branch names on lines 10/11 match the names in your repo (e.g. `master` vs. `main` and `dev` vs. `Dev`)
11. Commit and push the code to your new branch
    - `git add -A`
    - `git commit -a -m "set up autobuild for GitHub actions"`
    - `git push --set-upstream origin implement-autobuild` 
12. Set up a PR on github to merge the `implement-autobuild` branch in to `dev`.  Sample PR text is below. 

Once the PR is merged, the GitHub actions should run automatically whenever code is pushed to `dev` or `master`.

## Appendix 1 - Sample PR text
```
# Overview

Set up automatic builds whenever code is pushed to `Dev` or `master` branches using standard Prep process. See [this page](https://github.com/BioPharmSoftGrp/PREP/wiki/Automatic-Build-Cache) for details. 

# Test Notes

Confirm that actions ran as expected on pushes to the `implement-autobuild` branch, and that there is a `.tar.gz` file in the `dev` folder of the `autobuild` branch. If additional confirmation is desired, you can manually trigger the github action or push another commit to this branch, and confirm that the action is re-run. 
```

## Appendix 2 - Set-up script

```

git checkout -b implement-autobuild

# Initialize empty autobuild branch
git checkout --orphan autobuild
git reset --hard
git commit --allow-empty -m "Init autobuild"
git push --set-upstream origin autobuild

# set up separate worktree for builds
git checkout implement-autobuild
rm -rf build
git worktree add build autobuild
echo "build" >> .gitignore

# copy github action scripts to repo 
mkdir .github
mkdir .github/workflows
curl -X GET "https://raw.githubusercontent.com/BioPharmSoftGrp/PREP/master/.github/workflows/R-build-dev.yaml" > "./.github/workflows/R-build-dev.yaml"
curl -X GET "https://raw.githubusercontent.com/BioPharmSoftGrp/PREP/master/.github/workflows/R-build-master.yaml" > "./.github/workflows/R-build-master.yaml"
git add -A
git commit -a -m "set up autobuild for GitHub actions"
git push --set-upstream origin implement-autobuild

```

