Installing the plugin on a Liferay instance can be done using the "Install from URL" provided by Liferay App manager

# Obtain the URL for the plugin release

* Go to the [release](https://github.com/unparallel-innovation/iot-catalogue-plugin-liferay/releases/latest) page on this repository

![Install plugin](images/installPluginFromWeb/image1_3.png)

* On the assets right click hover "iot-catalogue-plugin-liferay.war" and select "Copy Link" ("Copy Link Address" for chrome)

![Install plugin](images/installPluginFromWeb/image2_3.png)

# Install plugin on a Liferay Instance

* Open the App Manager, Open Menu -> Control Panel -> App Manager

![Install plugin](images/installPluginFromWeb/image3_3.png)
![Install plugin](images/installPluginFromWeb/image5_3.png)

* Open "Install from URL" popup, top menu (top right) -> "Install from URL"

![Install plugin](images/installPluginFromWeb/image6_3.png)

* Paste the url copied on the first step and click on install

![Install plugin](images/installPluginFromWeb/image7_3.png)

* The plugin will take a couple of minutes to install
* After the installation you can search by "iot-catalogue" to obtain a list of the modules installed for the plugin

![Install plugin](images/installPluginFromWeb/image8_3.png)

* You must following those [steps](Process plugin updates with new DB schemes) When upgrading from a version of the plugin with an older database schema.