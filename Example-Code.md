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
library(stringr)
customUI <- "{{MODULE_ID}}UI <- function(){
        return(span('this is a HIGHLY CUSTOMIZED placeholder for {{MODULE_ID}} module'))
        }"
BaSS::Adddules(
    strModuleID="CustomTemplateNewModule",
    strNewModuleUITemplate=customUI
)

```

