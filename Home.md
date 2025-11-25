### STEPS TO UPDATE PACKAGE:

* Create `dev` branch to start making changes
* Check to make sure `Generate documentation with Roxygen` box is ticked in RStudio (Tools >> Project Options >> Build Tools)
* Check to make sure documentation is produced with each package build (Tools >> Project Options >> Build Tools >> configure)
* Update Vignette
* `devtools::document()`
* Install package and restart (button Rstudio)
* Check package (button Rstudio)
* Update `NEWS`
* Update `DESCRIPTION` with new version number
* Push to git
* Pull request for `dev` branch in to master once deemed stable to be on Github
* Create new 'release' on Github
* [Make new badge](https://rozaxe.github.io/factory/) for page

### ADDITIONAL STEPS FOR CRAN UPDATE:
* `devtools::check_win_release()` #check on win release (should receive one email)
* `devtools::check_win_devel()` #check on win devel (should receive one email)
* `devtools::check_mac_release()` #check on mac release (need to check link given)
* `rhub::rhub_check()` #check on rhub (follow instructions if not yet setup)
* `codemetar::write_codemeta()` #update json
* `revdepcheck::revdep_check(num_workers = 4)` #Check reverse dependencies
* Update `cran-comments`
* `devtools::spell_check()` #check spelling
* `devtools::release()` #RELEASE PACKAGE
