To install and update the tprsats package, _manually_ enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message). This process may take some time depending on what packages need to be installed or updated.

> **Note** If you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. `install.packages("remotes")`
    - The console will read DONE (remotes) when finished.
2. `remotes::install_github("dnepple/tprstats@*release")`
    - If asked: These packages have more recent versions available. Which would you like to update? Type **2** to update CRAN packages.
    - The console will read DONE (tprstats) when finished.
3. `tprstats::setup()`

### Troubleshooting
If you encounter any errors, please try the following first. 

* Restart R. You can restart R from the RStudio menu by selecting Session > Restart R.
* Update your existing packages. Go to the [[Update R Packages]] page to learn more. 

If this does not help, please check [[Known Issues and Solutions]].