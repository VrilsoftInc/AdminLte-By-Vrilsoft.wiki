Welcome to the AdminLte-By-Vrilsoft wiki!

### Getting Started

Download the project to your computer or empty folder where you want to work or use the project in Visual Studio. 
Open the project file and start editing the files to your liking. 

To add custom sections to new views, you will need to create new controllers for your pages, setup a model and a new view. 
For each new view, you can add the _**content**_ portion of any AdminLte.Io themed page to the view, and that will add the body of the content to your new page. 

In the _Layout file in the shared view folder, you will find that file contains all the head, body and footer and navigation menu for the theme to function correctly. The _**RenderBody**_ text is what renders your non shared views from your controllers to the main _Layout file. That is why you only need to add the content <!-- Content --> section of any AdminLte.Io page to your new views. 

When you add a controller, you will need to manually add a route to your routeconfig file in the [app start folder](https://github.com/VrilsoftInc/AdminLte-By-Vrilsoft/tree/master/App_Start). There are already example routes configured, working and listed on the config file for you to construct you own for any new controllers or actions you add to those controllers. 

If you have any questions or suggestions, [you may let us know](https://github.com/VrilsoftInc/AdminLte-By-Vrilsoft/issues/new/choose).

