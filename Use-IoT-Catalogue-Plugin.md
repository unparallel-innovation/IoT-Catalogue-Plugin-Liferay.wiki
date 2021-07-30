# IoT Cataloge Plugin usage guide

Learn how to configure and use the IoT Catalogue Plugin to list on your liferay instance

You must be logged in with an Administrator user


# Create listing pages

## Create page to list the IoT Catalogue components

* Move the mouse over the navigation menu
* And select + -> Add Page

![Add page](images/use_iot_catalogue_plugin/image2.png)

* Select Blank, enter the name of the page and click on Add

![Add page](images/use_iot_catalogue_plugin/image3.png)
![Add page](images/use_iot_catalogue_plugin/image4.png)

* On the right area go to Widgets -> Content Managemet and drag "IoT Component List Header" to the middle area

![Add fragment](images/use_iot_catalogue_plugin/image5.png)
![Add page fragment](images/use_iot_catalogue_plugin/image6.png)

* On the right area go to Fragments -> Container and drag "Container" to the middle area
* Then click on the container and set the container width to "Fixed Width"

![Add page fragment](images/use_iot_catalogue_plugin/image7.png)
![Set container](images/use_iot_catalogue_plugin/image8.png)

* On the right area go to Widgets -> Highlighted (or Content Managemet) and drag "Asset Publisher" to the container created on the previous step

![Add asset publisher](images/use_iot_catalogue_plugin/image9.png)

* Open asset publisher configuration by moving the mouse over the asset publisher, selecting the 3 dots menu (top right) and then Configuration

![Configure asset publisher](images/use_iot_catalogue_plugin/image10.png)

* Go to Asset Selection -> Source and select "IoT Catalogue Component"

![Configure asset publisher](images/use_iot_catalogue_plugin/image11.png)

* Go to Display Settings and enable pagination by going to Pagination Type and selecting "Regular"
* You can select also a different template by going to the Display Template option
* On the bottom right select save then close

![Configure asset publisher](images/use_iot_catalogue_plugin/image12.png)

* Publish the page by clicking on the top right "Publish" button

![Publish component page](images/use_iot_catalogue_plugin/image13.png)

* The component page is now published and available

## Create page to list the IoT Catalogue validations

* Move the mouse over the navigation menu
* And select + -> Add Page

![Add page](images/use_iot_catalogue_plugin/image15.png)

* Select Blank, enter the name of the page and click on Add

![Add page](images/use_iot_catalogue_plugin/image3.png)
![Add page](images/use_iot_catalogue_plugin/image16.png)

* On the right area go to Widgets -> Content Managemet and drag "IoT Validation List Header" to the middle area

![Add fragment](images/use_iot_catalogue_plugin/image53.png)
![Add page fragment](images/use_iot_catalogue_plugin/image17.png)

* On the right area go to Fragments -> Container and drag "Container" to the middle area
* Then click on the container and set the container width to "Fixed Width"

![Add page fragment](images/use_iot_catalogue_plugin/image18.png)
![Set container](images/use_iot_catalogue_plugin/image19.png)

* On the right area go to Widgets -> Highlighted (or Content Managemet) and drag "Asset Publisher" to the container created on the previous step

![Add asset publisher](images/use_iot_catalogue_plugin/image20.png)

* Open asset publisher configuration by moving the mouse over the asset publisher, selecting the 3 dots menu (top right) and then Configuration

![Configure asset publisher](images/use_iot_catalogue_plugin/image21.png)

* Go to Asset Selection -> Source and select "IoT Catalogue Validation"

![Configure asset publisher](images/use_iot_catalogue_plugin/image22.png)

* Go to Display Settings and enable pagination by going to Pagination Type and selecting "Regular"
* You can select also a different template by going to the Display Template option
* On the bottom right select save then close

![Configure asset publisher](images/use_iot_catalogue_plugin/image23.png)

* Publish the page by clicking on the top right "Publish" button

![Publish validation page](images/use_iot_catalogue_plugin/image25.png)

* The validation page is now published and available

# Create page to process redirect from IoT Catalogue

Since this plugin is embedding the IoT Catalogue page on a liferay instance and we want IoT Catalogue page cards to redirect to our liferay page we must create a page to process the redirect from IoT Catalogue.

## Create page to process redirect for IoT Catalogue Component

* Move the mouse over the navigation menu
* And select + -> Add Page

![Add page](images/use_iot_catalogue_plugin/image26.png)

* Select Blank, enter the name of the page and click on Add

![Add page](images/use_iot_catalogue_plugin/image3.png)
![Add page](images/use_iot_catalogue_plugin/image27.png)

* Since this page is just to process the redirect, it can be hidded from the top menu
* On the top right select the gear the toggle "Hidden from navigation menu widget" toggle
* Go to the bottom of the page, select save then cancel to close the configuration page

![Hide page](images/use_iot_catalogue_plugin/image28.png)
![Hide page](images/use_iot_catalogue_plugin/image29.png)
![Hide page](images/use_iot_catalogue_plugin/image30.png)

* On the right area go to Fragments -> Container and drag "Container" to the middle area
* Then click on the container and set the container width to "Fixed Width"

![Add container](images/use_iot_catalogue_plugin/image32.png)
![Add container](images/use_iot_catalogue_plugin/image33.png)

* On the right area go to Widgets -> Content Managemet and drag "IoT Component Element Renderer" to the container created on the previous step

![Add element renderer](images/use_iot_catalogue_plugin/image34.png)

* Publish the page by clicking on the top right "Publish" button

![Publish the page](images/use_iot_catalogue_plugin/image35.png)

## Create page to process redirect for IoT Catalogue Validation

* Move the mouse over the navigation menu
* And select + -> Add Page

![Add page](images/use_iot_catalogue_plugin/image36.png)

* Select Blank, enter the name of the page and click on Add

![Add page](images/use_iot_catalogue_plugin/image3.png)
![Add page](images/use_iot_catalogue_plugin/image37.png)

* Since this page is just to process the redirect, it can be hidded from the top menu
* On the top right select the gear the toggle "Hidden from navigation menu widget" toggle
* Go to the bottom of the page, select save then cancel to close the configuration page

![Hide page](images/use_iot_catalogue_plugin/image38.png)
![Hide page](images/use_iot_catalogue_plugin/image39.png)
![Hide page](images/use_iot_catalogue_plugin/image40.png)

* On the right area go to Fragments -> Container and drag "Container" to the middle area
* Then click on the container and set the container width to "Fixed Width"

![Add container](images/use_iot_catalogue_plugin/image42.png)
![Add container](images/use_iot_catalogue_plugin/image43.png)

* On the right area go to Widgets -> Content Managemet and drag "IoT Validation Element Renderer" to the container created on the previous step

![Add element renderer](images/use_iot_catalogue_plugin/image44.png)

* Publish the page by clicking on the top right "Publish" button

![Publish the page](images/use_iot_catalogue_plugin/image45.png)

# Add subscription

Now that have successfully configured the liferay pages to use the plugin, you must add a subscription with IoT Catalogue

* Open the left menu by using the menu icon on the top left
* Then go to Content & Data -> IoT Catalogue Element List -> Add Subscription 

![Add subscription](images/use_iot_catalogue_plugin/image54.png)
![Add subscription](images/use_iot_catalogue_plugin/image46.png)
![Add subscription](images/use_iot_catalogue_plugin/image47.png)

* Set subscription data
* Enter the token you obtained
* For component page path and validation page path, enter the relative path to the process redirect pages you created on the previous step
* Select the user which "owns" the data on the liferay instance
* Select the site where the data should be available
* Select save and you must know have a sucessfully subscription

![Add subscription](images/use_iot_catalogue_plugin/image48.png)

* You know should be able to see the iot catalogue components and validations by navigating on the listing pages, you can click in a item to see more details about the component/validation

![Listing Page](images/use_iot_catalogue_plugin/image49.png)
![Listing Page](images/use_iot_catalogue_plugin/image50.png)
![Listing Page](images/use_iot_catalogue_plugin/image51.png)
![Listing Page](images/use_iot_catalogue_plugin/image52.png)

* You can also use liferay built in search, to look for IoT Component validations and components

![Search](images/use_iot_catalogue_plugin/image55.png)
![Search](images/use_iot_catalogue_plugin/image56.png)
