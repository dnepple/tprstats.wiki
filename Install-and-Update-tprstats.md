Be aware that this process may take some time depending on what packages need to be installed or updated. _Manually_ enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message).

If, at any point, you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. `install.packages("devtools")`
    - The console will read `DONE (devtools)` when finished.
2. `devtools::install_github("dnepple/tprstats")`
    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.
    - The console will read `DONE (tprstats)` when finished.
3. `tprstats::setup()`

### Troubleshooting
You may get an error message indicating a package failed to install: `Error tprstats could not be installed because 'car' failed to install.` 

Solution: When a package, such as 'car', fails to install, you can fix the problem by installing the package separately. The following command will install the car package, but you can use this to install any package: `install.packages("car")`

After installing any missing packages, you should be able to successfully rerun the install commands listed above. 