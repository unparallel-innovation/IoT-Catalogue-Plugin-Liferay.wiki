This plugin allows to show on a Liferay instance the content of IoT Catalogue elements (components and validations), they will be integrated with the Liferay ecosystem therefore the elements will be displayed using the portal theme and they will be searchable using the Liferay default search engine.   


<p align="center">
   <img src="images/architecture/image1.png" alt="drawing" width="700"/>
</p>

A more technical overview will be given below and a description will be given about each one of the plugin concepts and its key points.

# Entities

## IoT Catalogue

* The instance of IoT Catalogue running on [www.iot-catalogue.com](https://www.iot-catalogue.com).
* It contains endpoints to allow connection with external entities.
* On this architecture IoT Catalogue is responsible for providing the data.


## Liferay Instance

* A server which is running a Liferay instance with the IoT Catalogue plugin installed.
* On this architecture this entity is going to use the data provided by IoT Catalogue to display it to the user.

# Data Persistence

In order to take advantage of all Liferay internal features (ex: search, data indexing) the data received from IoT Catalogue by the Liferay instance must be persisted and synchronised on its own db, each type of data will be described by a data model which will be transformed into a generic type of data called [asset](https://help.liferay.com/hc/pt/articles/360018157931-Assets-Integrating-with-Liferay-s-Framework).

## Asset

* An asset is a generic Liferay type of data supporting a common format which can be used anywhere on the Liferay Portal, including the search.
* Each type of asset is tied to a data model, and when an element (which uses the model) is added to the Liferay instance, the corresponding asset is generated.
* Each asset type have its own render 
  * It defines what the user should see when he clicks on the asset to see its details.
  * For IoT Catalogue elements the asset render will allow to show the IoT Catalogue bars (integration done using iframe).

In order to feed the data persistence layer of the Liferay instance with IoT Catalogue elements, a data subscription must be established between IoT Catalogue and the Liferay Instance. 

# Data Subscription

* When the Liferay instances asks for data on IoT Catalogue a data subscription is made which will allow IoT Catalogue to send data about the elements to the Liferay instance.
* In order to use all the features provided by the Liferay instance including the search, the data received is persisted on Liferay as assets
* When the data changes on IoT Catalogue a real time update is sent to the Liferay instance in order to keep the Liferay db up to date.
* When the user removes the data description from the Liferay instance, all the data persisted on the Liferay instance is deleted.

The following [section](https://github.com/unparallel-innovation/iot-catalogue-plugin-liferay/wiki/Block-Diagram) will give more details about the structure for each entity.