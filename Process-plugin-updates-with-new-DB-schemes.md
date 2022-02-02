Some plugin updates requires updating the database structure to a newer version, and when you install a plugin version with a newer database structure version you are required to do the following steps to run the version specific db update scripts provided on the plugin version

# Open the gogo shell

This shell is provided on liferay web interface and is available to admin users
 
*  Open the shell by going to Top Menu -> Control Panel -> Gogo Shell

![Open gogo shell](images/upgradeProcess/image1.png)
![Open gogo shell](images/upgradeProcess/image2.png)
![Open gogo shell](images/upgradeProcess/image3.png)

# Execute pending upgrades


* Run the following command to check pending updates
```
upgrade:checkAll
```

![Open gogo shell](images/upgradeProcess/image5.png)

* If there is any pending updgrade run the following command to proceed with the update

```
upgrade:execute com.lot_catalogue.service
```

![Open gogo shell](images/upgradeProcess/image7.png)

* After running the steps the required database version required by the plugin should meet the version of the db running on the instance