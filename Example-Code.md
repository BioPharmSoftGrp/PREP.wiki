# Code examples for testing BaSS

This page provides several code examples that can help you get started creating shiny applications in BaSS. 

## Set up

Install and load BaSS as follows:

```
remotes::install_github("BioPharmSoftGrp/BaSS")
library(BaSS)
```

Unless noted, the examples below create new apps in your working directory, so call `setwd()` if desired before running these examples. Finally, while it's not required, we highly recommend using BaSS in RStudio since it makes switching between .rproj files very easy.  

## Example 1 - Create and run an shiny app package

To create an app saved as an R package, call: 

```
CreateApp(strName="Example1")
usethis::proj_activate("Example1") #Activate the project for your new app
```

This should create a new folder in your working directory containing your app and open it in a new RStudio session.  The proj_activate will open the R Studio project which is the same as opening it through File->Open Project... 

To run the app call the following in the new session: 

```
devtools::install() #install the app
Example1::RunApp()
```

## Example 2 - Create and run a standalone shiny app

We generally recommend creating apps within packages, but creating a standalone app is very similar. 

```
CreateApp(strName="Example2", strType="standalone")
```

Then browse to `/Example2/ShinyApp.R` and click "Run App" in the RStudio header to open the app. 

## Example 3 - Add a tab to your app

BaSS makes it easy to customize the tabs in your app. Just create a new app: 

```
CreateApp(strName="Example3", vModuleIDs=c("Home")) #vModuleIDs lets you select which of the pre-loaded modules should be included in your app
usethis::proj_activate("Example3")
```

And call the `AddModule()` function in the new session:

```
BaSS::AddModule("Simulation") #adding in the predefined simulation module
BaSS::AddModule("CustomModule") #adding a new "custom" module
devtools::document() #update documentation
devtools::install() #install app with new module
Example3::RunApp()
```

The resulting app, should have tabs for "Home", "Simulation" and "CustomModule"

## Example 4 - Custom Module Template

BaSS support custom module templates via the {whisker} package. First, create an app with `CreateApp()` (as shown above), then in the new session:

```
#Add new module using a custom templates
customUI <- "{{MODULE_ID}}UI <- function(){
        return(span('this is a HIGHLY CUSTOMIZED placeholder for {{MODULE_ID}} module'))
        }"
BaSS::AddModules(
    vModuleIDs=c("CustomTemplateNewModule"),
    strUITemplate=customUI
)
devtools::document() #update documentation
devtools::install() #install app with new module
Example4::RunApp()
```

## Example 5 - Custom Module Template loaded from a file

Create an app with `CreateApp()` and in the new session:

```
BaSSPath <- "/Users/jeremy/Sites/github/BaSS/" #update with the path to your BaSS install
customUI <- paste(readLines(paste0(BaSSPath,"/inst/library/app/mod_DemoTemplateUI.R")),collapse="\n")
customServer <- paste(readLines(paste0(BaSSPath,"/inst/library/app/mod_DemoTemplateServer.R")),collapse="\n")
BaSS::AddModules(
    vModuleIDs=c("CustomTemplateNewModuleFromFile"),
    strUITemplate=customUI,
    strServerTemplate=customServer
)
devtools::document()
devtools::install()
Example5::RunApp()

```

## Example 6 - Custom Module with subtabs

Create an app with `CreateApp()` and in the new session:

```
BaSS::AddTab("test1",vSubtabIDs=c("sub1","sub2"))
devtools::document()
devtools::install()
Example6::RunApp()

```

## Example 7 - Module names with spaces and special characters

As of v0.7, custom labels (with characters and special characters) are allowed when creating new modules. For example: 

```
CreateApp(strName="Example7", vModuleIDs=c("Home","Test A Module", "Special! Characters? Removed?!@"))
usethis::proj_activate("Example7")

# in new window
BaSS::AddTab("test With!@#!@ Subtabs",vSubtabIDs=c("sub tab 1!@","!@ subtab2 !@"))
BaSS::AddModule("On3 M0r3 M0d")
devtools::document()
devtools::install()
Example7::RunApp()
```