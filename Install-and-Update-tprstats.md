Be aware that this process may take some time depending on what packages need to be installed or updated. **Manually** enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message):

If, at any point, you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. Install or update the devtools package: ```install.packages("devtools")```
    - The console will read `DONE (devtools)` when finished.
2. Install the tprstats package using devtools: ```devtools::install_github("dnepple/tprstats")```
    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.
    - The console will read `DONE (tprstats)` when finished.
3. Install additional packages used in the course: ```tprstats::setup()```