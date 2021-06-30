You can update R packages from CRAN by using the RStudio menu or the RStudio Console. Instructions for each method are included below. This process may take some time depending on what packages need to be installed or updated.

> **Note** If you are asked: Do you want to install from sources the package which needs compilation? Type no.

## Update Packages Using RStudio
1. In the RStudio menu, select **Tools > Check for Package Updates...**
2. Click **Select All**.
3. Click **Install Updates**.

You can also use **Tools > Check for Package Updates...** to update packages individually.

## Update Packages Using the Console

_Manually_ enter the following command in the RStudio Console (if you copy-and-paste these commands, you’ll get an error message): 

```update.packages(ask=FALSE)```

This command will update all R packages. `ask=FALSE` prevents R from asking permission to update each and every package.