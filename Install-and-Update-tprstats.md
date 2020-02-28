To install and update the tprsats package, _manually_ enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message). This process may take some time depending on what packages need to be installed or updated.

> **Note** If you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. `install.packages("devtools")`
    - The console will read DONE (devtools) when finished.
2. `devtools::install_github("dnepple/tprstats")`
    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.
    - The console will read DONE (tprstats) when finished.
3. `tprstats::setup()`

### Troubleshooting
If you encounter any errors, make sure all other R packages are up to date. Go to the [[Update R Packages]] page to learn more. 

You should now be able to update tprstats using the steps listed above. 