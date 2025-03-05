To install tprsats and other package, we recommend using [Pak](https://pak.r-lib.org/). Pak is a modern alternative to R's `install.packages()`. Pak allows parallel downloads, making it much faster than `install.packages()`. It also includes a dependency resolver that makes it safer and less error prone.

The installation instructions for Pak can be found [here](https://pak.r-lib.org/index.html#arrow_down-installation ). Installing the Pak binary from GitHub is generally recommended. If you do not install from GitHub, you may have to go through the additional steps of installing a C Compiler.

After installing Pak, you can install the tprstats package and other course packages by entering the following command in the R Console:

`pak::pkg_install("dnepple/tprstats@pak", dependencies=TRUE)` 


> **Note** If you are asked: Do you want to install from sources the package which needs compilation? Type no.


### Troubleshooting
If you encounter any errors, please try the following. 

* Restart R. You can restart R from the RStudio menu by selecting Session > Restart R.

If this does not help, please check [[Known Issues and Solutions]].