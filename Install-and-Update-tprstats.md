The steps are the same for installing and updating the tprstats package. **Manually** enter the following commands in the RStudio Console (if you copy-and-paste these commands, you’ll likely get an error message):

> If, at any point, you are asked: Do you want to install from sources the package which needs compilation? Type no.

1. ```install.packages("devtools")```

2. ```devtools::install_github("dnepple/tprstats")``` 

    - If asked: These packages have more recent versions available. Which would you like to update? Type **3**.

3. ```tprstats::setup()```