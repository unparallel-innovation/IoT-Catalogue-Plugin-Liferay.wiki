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
