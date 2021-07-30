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

