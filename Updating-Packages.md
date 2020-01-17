You can update R packages from CRAN by using the RStudio menu or the RStudio Console. Instructions for each method are included below. This may take a while depending on how recently you updated your packages.

> If at any point, you are asked: Do you want to install from sources the package which needs compilation? Type no.

## Update Packages Using RStudio
1. In the menu, click **Tools>Check for Package Updates...**
2. Click **Select All**.
3. Click Install Updates.

You can also use **Tools>Check for Package Updates...** to update packages individually.

## Update Packages Using the Console

MANUALLY enter the following command in the RStudio Console (if you copy-and-paste these commands, you’ll get an error message): 

```update.packages(ask=False)```

This command in the console will update all R packages. ask=FALSEprevents R from asking permission to update each and every package.