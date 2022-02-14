Learn how to import into a eclipse workspace the IoT Catalogue Plugin and how to run a development version of a Liferay server which uses the plugin

# Requirements

* Eclipse IDE for Java Developers (tested on version: 2021-03 (4.19.0))
* OracleJDK11
* [Liferay IDE for Eclipse](https://liferay.dev/project/-/asset_publisher/TyF2HQPLV1b5/content/ide-installation-instructions?_ga=2.120589000.1142683980.1627553997-849403198.1621957712)
* Liferay CE Portal version 7.3.x (tested on 7.3.6 ga7)


# Steps

## Clone the plugin from the GitHub repository

* Open the Git Repositories view by going Window -> Show View -> Other -> Git -> Git Repositories


![Select Git Repositories view](images/import_project_from_eclipse/image1.png)
![Select Git Repositories view](images/import_project_from_eclipse/image2.png)

* Select option "Clone a Git Repository", and enter the URI "https://github.com/unparallel-innovation/iot-catalogue-plugin-liferay"
* Select Next -> Next and then choose the directory where the repository will be cloned, it could be inside the workspace directory

![Clone Git Repository](images/import_project_from_eclipse/image4.png)
![Clone Git Repository](images/import_project_from_eclipse/image5.png)
![Clone Git Repository](images/import_project_from_eclipse/image6.png)

## Import cloned project into workspace

* Import as a "Liferay Workspace Project", select File -> Import -> Liferay -> Liferay Workspace Project

![Import as a "Liferay Workspace Project"](images/import_project_from_eclipse/image7.png)
![Import as a "Liferay Workspace Project"](images/import_project_from_eclipse/image8.png)

* Select the folder containing the repository, select Finish and then open perspective to open Liferay Workspace perspective

![Import as a "Liferay Workspace Project"](images/import_project_from_eclipse/image9.png)
![Import as a "Liferay Workspace Project"](images/import_project_from_eclipse/image10.png)

## Run a liferay server instance using the plugin

* Right click on Servers Tab (bottom left) and select New -> Server

![Add Liferay Server](images/import_project_from_eclipse/image11.png)

* Click on browser and choose the liferay ce portal bundle folder
* Click on start button to start the server, wait until the server is started
![Add Liferay Server](images/import_project_from_eclipse/image12.png)
![Add Liferay Server](images/import_project_from_eclipse/image13.png)

* Drag "iot-catalogue-elements-api" and "iot-catalogue-elements-service" to the server instance
![Drag modules](images/import_project_from_eclipse/image14.png)

* Drag "iot-catalogue-elements-list" to the server instance
![Drag modules](images/import_project_from_eclipse/image15.png)

## Check if the plugin is installed

* Open the browser and go to the running instance (usually http://127.0.0.1:8080)
* Configure the instance and login with a Admin user
* Open the side menu and select Content & Data -> IoT Catalogue Elements List
* You should be able to see the plugin Admin Portlet

![Plugin admin portlet](images/import_project_from_eclipse/image16.png)
