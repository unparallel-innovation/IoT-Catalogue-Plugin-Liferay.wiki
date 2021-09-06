## When a component or validation is open is possible to see its image, name and description but the bars are not appearing 

Since iot-catalogue.com is served through HTTPS (HTTP with encryption), if your liferay instance is being served through HTTP (non secure protocol) you will be unable to embed the IoT Catalogue page (therefore its bars) on your liferay instance.

To solve this issue you must update your server to enable support to HTTPS.

## Error during plugin import "unsupported class file major version 60"

It happens when gradle is using the wrong java version, gradle must use jdk v11

Set the right version of jdk on graddle.properties

```
org.gradle.java.home=/path_to_jdk_directory
```

## Modules folder doesnt appear under the workspace

You must reimport the project

* Right click on iot-catalogue-plugin-liferay -> delete (DO NOT CHECK "delete project content on disk")
* Re import the project by following [this](Import-project-to-eclipse#import-cloned-project-into-workspace) 

## A blank page appears when a non admin user try to see the details of a element through the search

This is a known [issue](https://issues.liferay.com/browse/LPS-122840) from Liferay Portal, which prevents assets to be displayed to non admin users through the search

We verified this issue on version 7.3.5 CE GA6 of the portal, we overcome this situation by updating the portal to the version 7.5.6 CE GA7.

You can follow the following steps to test if this issue happens on your instance:
* Login with an admin account
* [Create a "Basic Web Content" Asset](https://help.liferay.com/hc/en-us/articles/360017892812-Creating-Web-Content), Side menu -> Content & Data -> Web Content -> Add Icon -> Basic Web Content
* Logout or switch to a non admin user
* Search for the asset you added and then try to open it
* If you see a blank its because the issue is present on your liferay instance version
* You should update your liferay instance to a newer version