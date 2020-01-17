# Updating R and RStudio

Use these instructions only if you already have R and RStudio installed. If you are installing R and RStudio for the first time, see the [[installation instructions|Installing R and RStudio]].

## Updating R on a Mac
To update R on a Mac:
1. Close RStudio.
2. Go to [https://https/cran.r-project.org/bin/macosx/](https://https/cran.r-project.org/bin/macosx/)
3. Download the Latest Release.
4. Double-click the download file andfollow the onscreen instructions to complete installation.

## Updating R on Windows
To update R on Windows, you will use the installR package. You will only need to install this package once. If you already have installr installed, you can skip to step 2.

> Depending on your firewall setup, you may need to grant R access to the internet.

1. Restart R by clicking **Session>Restart R...** in the menu.
2. To install the installr package, enter the following command in the Console: `install.packages("installr")`
3. To update R, enter the following command in the Console: `installr::updateR()`
4. Answer the on-screen instructions as follows:
    1. There is a new version of R for to download! Click ok.
    2. Do you want to use the Rgui? Click no.
    3. Do you wish to see the NEWS regarding this new version of R? Click No.
    4. Do you wish to install the latest version of R? Click Yes.
    5. Select the Language to use during the installation: English. Click ok.
    6. Do you wish to copy your packages from the older version of R to the newer version of R? Click Yes.
    7. Once your packages are copied to the new R, do you wish to KEEP the packages from the library in the OLD R installation? No
    8. Do you wish to copy your ‘Rprofile.site’ from the older version of R to the newer version of R? Click Yes.
    9. Do you wish to update your packages in the newly installed R? Click yes.
    10. Do you wish to quit R (your workspace will not be saved)? Click no.

## Updating RStudio
To update RStudio on Windows or Mac: 
1. Open RStudio 
2. In the menu, click **Help>Check for Updates...**
3. Click **Quit and Download**. This will quit RStudio and open a download link in your web browser. 
4. Click **Download** under “RStudio Desktop Open Source License Free.” 
5. 5. Click **Download RStudio** and save the download file. It should recognize and recommend the correct download file for your computer system (e.g., Windows, Mac, etc.)
6. Double-click the download file and follow the onscreen instructions to complete the installation. 
