Guide on how create to a module (jar) able to override language properties of the plugin.

This is useful to change the "IoT Catalogue Component" and the "IoT Catalogue Validation" label.

# Requirements

You must have the version [1.7.1](https://github.com/unparallel-innovation/IoT-Catalogue-Plugin-Liferay/releases/tag/1.7.1) (or more recent) of the plugin intalled on your instance

# Steps

## Create a new project

Create a Project -> Liferay Workspace Project

![Add project](images/appLocalization/image1.png)
![Add project](images/appLocalization/image2.png)
![Add project](images/appLocalization/image3.png)
![Add project](images/appLocalization/image4.png)

## Add a new Liferay module

Select "mvc-portlet" as a template

![Add project](images/appLocalization/image5.png)
![Add project](images/appLocalization/image6.png)

## Delete files not required 

Since the only file required will be the file used for translation 

![Add project](images/appLocalization/image7.png)

## Define language keys

Define the following keys to rename how the "IoT Catalogue Component" and "IoT Catalogue Validation" appears

```
model.resource.com.iot_catalogue.model.IoTComponent=Asset
model.resource.com.iot_catalogue.model.IoTValidation=Success Story
```

![Add project](images/appLocalization/image8.png)

## Configure the module to override the plugin language properties

Open the bnb.bnb file in "Source" mode, by selecting the file and choose the "Source" option, then add the following code to the bnb.bnb file of your module, where BUNDLE-SYMBOLIC-NAME is the bundle symbolic name of your project.

```
Provide-Capability:\
liferay.resource.bundle;resource.bundle.base.name="content.Language",\
liferay.resource.bundle;resource.bundle.aggregate:String="(bundle.symbolic.name=<BUNDLE-SYMBOLIC-NAME>),(bundle.symbolic.name=com.iot_catalogue.service)";bundle.symbolic.name=com.iot_catalogue.service;resource.bundle.base.name="content.Language";service.ranking:Long="2";\
servlet.context.name=iot-catalogue-web
```

![Add project](images/appLocalization/image9.png)
![Add project](images/appLocalization/image10_2.png)

## Build the project

Build the project using graddle tasks, the jar will be available on the following location after this operation

```
/WORKSPACE/modules/MODULE_NAME/build/libs
```

![Add project](images/appLocalization/image11.png)

## Install the module

Install the module on your liferay instance 

Control Panel -> App Manager -> 3 dots menu -> Upload File

![Add project](images/appLocalization/image12.png)
![Add project](images/appLocalization/image13.png)
![Add project](images/appLocalization/image14.png)

Your instance should be showing the new names by now

![Add project](images/appLocalization/image15.png)