To install and update the tprsats package, _manually_ enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message). This process may take some time depending on what packages need to be installed or updated.

> **Note** If you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. `install.packages("devtools")`
    - The console will read DONE (devtools) when finished.
2. `devtools::install_github("dnepple/tprstats")`
    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.
    - The console will read DONE (tprstats) when finished.
3. `tprstats::setup()`

### Troubleshooting
You may get an error message indicating a package failed to install: `Error tprstats could not be installed because 'car' failed to install.` 

**Solution:** Use the `install.packages()` command to install packages individually. When using the command, make sure to _use quotes_ when entering the name of the package. Here is an example of how to install the car package: 

`install.packages("car")`

After installing any missing packages, you should be able to successfully rerun the install commands listed above. 