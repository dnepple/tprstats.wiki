# Remotes::install_github fails due to 'Bad Credentials' - 01/09/25

### Error Message

```
> remotes: :install_github("dnepple/tprstats@*release")
Using GitHub PAT from the git credential store.
Error in github_resolve_ref.github_release(meta$ref %11% ref, meta, host = host, :
Cannot find repo dnepple/tprstats.
HTTP error 401.
Bad credentials
```

### Solution
This issue, related to the Remotes package, was discovered on 01/09/25. The R Infrastructure Team fixed the issue in [PR #819](https://github.com/r-lib/remotes/pull/819). The fix should appear in the next CRAN release. Once release, please run the following commands. 

```
# update to the latest version of Remotes
install.packages('remotes')
# install tprstats via Remotes, with auth_token=NULL
remotes::install_github("dnepple/tprstats@*release", auth_token=NULL)
```

## RStudio freezes when loading the plot3d package (macOS)

If RStudio freezes when loading the plot3d package, you will need to download and install Xquartz from [https://www.xquartz.org/](https://www.xquartz.org/). Please follow the directions in the Xquartz Installer. After installing Xquartz, restart RStudio. The problem should be fixed.

Xquartz is a graphics library that the plot3d package uses to render plots. It's unclear why some students have to download and install Xquartz separately, but it likely has to do with changes made in newer versions of macOS. 