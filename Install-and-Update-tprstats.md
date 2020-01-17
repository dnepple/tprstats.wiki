The steps are the same for installing and updating the tprstats package. Be aware that this process can take sometime depending on what packages need to be installed or updated. **Manually** enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message):

If, at any point, you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. ```install.packages("devtools")```
    - The console will read `DONE (devtools)` when finished.

2. ```devtools::install_github("dnepple/tprstats")``` 

    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.
    - The console will read `DONE (tprstats)` when finished.

3. ```tprstats::setup()```