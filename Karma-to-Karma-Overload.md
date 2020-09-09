If you have been using [Karma](https://www.spigotmc.org/resources/☯-karma-☯-1-8-1-15-burdens-blessings.71156/) and want to upgrade to Karma Overload, you should follow the below steps in order to avoid any issues.

1. Shut down your server
2. Delete Karma-<version>.jar from your plugins folder
3. Download Karma Overload and drag it into your plugins folder
4. Drag the Karma-Overload-<version>.jar file into your plugins folder
5. Delete the **lang** folder and **config.yml** file
6. Start your server, Karma Overload should be up and running

Even though Karma Overload does not support YAML data storage, it is still able to read it.
This means that any player data you had when using Karma will be read and loaded by Karma Overload with no issues, and then replaced with JSON data files instead (If you picked JSON as your data storage type).  