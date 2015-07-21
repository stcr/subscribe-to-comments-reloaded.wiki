Our Knowledge Page(KB) page includes information to walk you through the plugin settings and stuff.

1. <a href ="#Install-New-Release">Installing a new StCR release.</a>

<a name='Install-New-Release'>
## Installing a new StCR release.

Many times you report an issue and I take care of them, but then you have to wait until the release of the update is available on WordPress to test those changes.

On this KB section I will explain you how to download a new software releases and replace your current version.

* Download the pre_release version from GitHub https://github.com/stcr/subscribe-to-comments-reloaded/archive/pre_release.zip
* Unzip the file. You will find the following folders:

![StCR Pre Release folder](http://behstant.com/blog/wp-content/uploads/2015/07/pre_release.png)

  our target is the **subscribe-to-comments-reloaded** folder, inside is the plugin files.
* Now you need to replace the files in your WordPress with this new one. For this purpose **deactivate** StCR on the plugins administration page. Once you deactivate the plugin you are ready to upload the new files.
![Deactivate Plugin](http://behstant.com/blog/wp-content/uploads/2015/07/deactivate_plugin.png)
* Connect to your server via FTP and go to the plugins folder. Delete the subscribe-to-comments-reloaded folder.

![Plugin Folders at WordPress](http://behstant.com/blog/wp-content/uploads/2015/07/ftp-wp-content-plugins.png)

* Upload the new folder
* Activate Subscribe to Comments Again and check the version.
![Activate Plugin](http://behstant.com/blog/wp-content/uploads/2015/07/activate_plugin.png)

By this point you should have the new version of StCR and you are ready to start testing. Please feedback any issue that you find.
### NOTE
You can be notify of any Pre Release version by subscribing on this link: http://eepurl.com/biCk1b