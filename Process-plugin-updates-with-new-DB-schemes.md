Some plugin updates requires updating the database structure to a newer version, and when you install a plugin version with a newer database structure version you are required to do the following steps to run the version specific db update scripts provided on the plugin version

# Open the gogo shell

This shell is provided on liferay web interface and is available to admin users
 
*  Open the shell by going to Top Menu -> Control Panel -> Gogo Shell

![Open gogo shell](images/upgradeProcess/image1.png)
![Open gogo shell](images/upgradeProcess/image2.png)
![Open gogo shell](images/upgradeProcess/image3.png)

# Check pending upgrades


* Run the following command to check pending updates
```
upgrade:checkAll
```

![Open gogo shell](images/upgradeProcess/image5.png)