The following diagram gives a more detailed view for each entity and its endpoints, which are used for the communication between each one of the entity.

<p align="center">
   <img src="images/architecture/image2.png" alt="drawing" width="800"/>
</p>

# Endpoints

* **IoT Catalogue connector:** It provides to the Liferay Instance a secure communication channel with IoT Catalogue, which is authenticated by a user.
* **Data Subscription Service:** Endpoint responsible by providing to the Liferay instance a data subscription.
* **Image API:** Provides a method responsible for obtain the element image URL which will be shown on the asset page of the element.
* **URL Provider API:** This api provides an iframe url template which will allows the generation of the url required to embed each element bars on the asset page.

# Endpoint interactions

* **Connect and authenticate:** It will connect the Liferay instance to IoT Catalogue, and a user will be authenticated, after this step communication between both entities will be secure.
* **Subscribe to data:** Provides a data subscription to the Liferay Instance.
* **Call API methods:** Used to obtain the URL iframe and the image URL for each element.

The following [section](https://github.com/unparallel-innovation/iot-catalogue-plugin-liferay/wiki/Data-flows-between-entities) give details about the interactions required between both entities for data subscription.