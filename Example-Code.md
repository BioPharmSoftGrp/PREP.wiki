# Code examples for testing BaSS

## Create App as Package
```
#testN<-0
#Create default app as pacakge
testN<-testN+1
dir<-"/Users/jeremy/Sites/local/bass-test"
proj<-paste0("testapp",testN)
CreateApp(strDirectory =dir, strName=proj)
usethis::proj_activate(paste0(dir,"/",proj))
```

## Create standalone app
```
#Create default app standalone
testN<-testN+1
dir<-"/Users/jeremy/Sites/local/bass-test"
proj<-paste0("testapp",testN)
CreateApp(strDirectory =dir, strName=proj, bPackage=FALSE)
usethis::proj_activate(paste0(dir,"/",proj))
```

## Create App as Package and then add new tab 

```
CreateApp(strName="myNewApp")
usethis::proj_activate("myNewApp")
AddModule("CustomTab")
AddModule("AnotherTab")
```

## Simple example with custom modules

```
#Create app with just a home page
testN<-testN+1
dir<-"/Users/jeremy/Sites/local/bass-test"
proj<-paste0("testapp",testN)
CreateApp(strDirectory =dir, strName=proj, vModuleIDs="Home")
usethis::proj_activate(paste0(dir,"/",proj))

#Add the simulation module and a new module using the default template
BaSS::AddModules(vModuleID=c("Simulation","DefaultNewModule"))

#Add 1 new module using a custom templates
customUI <- "{{MODULE_ID}}UI <- function(){
        return(span('this is a HIGHLY CUSTOMIZED placeholder for {{MODULE_ID}} module'))
        }"
BaSS::AddModules(
    strModuleID="CustomTemplateNewModule",
    strNewModuleUITemplate=customUI
)

```

## Intermediate example with custom module loaded from file

```
#Create app with just a home page
testN<-testN+1
dir<-"/Users/jeremy/Sites/local/bass-test"
proj<-paste0("testapp",testN)
CreateApp(strDirectory =dir, strName=proj, vModuleIDs="Home")
usethis::proj_activate(paste0(dir,"/",proj))

#-- TO BE RUN IN NEW SESSION --#

#Add new module using a custom template loaded from files 
customUI <- paste(readLines("/Users/jeremy/Sites/github/BaSS/inst/library/app/mod_DemoTemplateUI.R"),collapse="\n")
customServer <- paste(readLines("/Users/jeremy/Sites/github/BaSS/inst/library/app/mod_DemoTemplateServer.R"),collapse="\n")
BaSS::AddModules(
    strModuleID="CustomTemplateNewModuleFromFile",
    strNewModuleUITemplate=customUI,
    strNewModuleServerTemplate=customServer
)

#update docs to load new dependencies, rebuild the app and run it.
devtools::document()
devtools::install()
RunApp()

```
