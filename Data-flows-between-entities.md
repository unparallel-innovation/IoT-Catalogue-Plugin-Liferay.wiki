Those flows describes the processes of communication between IoT Catalogue and the Liferay Instance, required for the subscription, process element updates and terminate the subscription.

# Connecting to IoT Catalogue

This flow describes the process of starting the communication between the Liferay instance and IoT Catalogue.

<p align="center">
   <img src="images/architecture/image3.png" alt="drawing" width="700"/>
</p>

* A web socket connection is established with IoT Catalogue.
* After the connection being established, the Liferay plugin attempts to login by providing a user token. 
* After having a secure connection, the Liferay instance subscribe to the user data.
* The plugin asks for a Iframe URL template by providing a redirect path which is the URL's on Liferay instance which the IoT Catalogue should redirect pages to (ex between component and use case page)

# Processing element update

This flow describes how the plugin is going to process each one of the element update coming from IoT Catalogue.

<p align="center">
   <img src="images/architecture/image4.png" alt="drawing" width="700"/>
</p>

* When a new element is added or update, it will be persisted on the Liferay instance.
* For each element the Liferay instance will obtain the url required to embed the bars on the asset page Iframe, and it will request the image url from IoT Catalogue.
* For each element added, updated or deleted its asset counterpart will be also updated, to ensure that the element info available on the Liferay instance is always up to date.

# Remove data subscription

This flow shows the process of removing the data subscription and therefore the data associated with the subscription.

<p align="center">
   <img src="images/architecture/image5.png" alt="drawing" width="700"/>
</p>

* The process of disconnecting starts when the user request to remove the subscription.
* When the Liferay is disconnected the subscription will be terminated and the user will logged out.
* After being disconnected all the elements obtained with the subscription will be deleted.