### STEPS TO UPDATE PACKAGE:

* Create `dev` branch to start making changes
* `devtools::document()` #updates documentation (help files)
* Update Vignette
* Install package and restart (button Rstudio)
* Check package (button Rstudio)
* Update `NEWS`
* Update `DESCRIPTION` with new version number
* Push to git (automatically checked on Ubuntu system with Travis)
* `devtools::check_rhub()` #check on rhub (should receive three emails)
* `devtools::check_win_devel()` #check on win devel (should receive one email)
* `codemetar::write_codemeta()` #update json
* `revdepcheck::revdep_check()` #reverse dependencies check
* Update `cran-comments`
* `devtools::spell_check()` #check spelling
* `devtools::release()` #RELEASE PACKAGE
* [Make new badge](https://rozaxe.github.io/factory/) for page

