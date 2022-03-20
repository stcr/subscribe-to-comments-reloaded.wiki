Our Knowledge Page(KB) page includes information to walk you through the plugin settings and stuff.

1. <a href ="#Install-New-Release">Installing a new StCR release.</a>
2. <a href ="#Update-StCR">Updating StCR.</a>
3. <a href ="#Real-Page">Create a Real Management Page.</a>
4. <a href ="#StCR-Link">StCR Clickable Links.</a>
5. <a href ="#StCR-Management-Message">StCR Management Message.</a>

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

<a name='Update-StCR'>

## Updating StCR.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/Lb6cVx2bBU8

<a name='Real-Page'>

## Create a Real Management Page.

Depending on your theme or on what other plugins you are using, you may get a "404" (page missing) error message when trying to manage subscriptions to a post. To work around this, you'll need to create an actual page with the expected permalink path. Follow these steps:

* Go to WP Admin > StCR > Management Page.
* Set “Virtual management page” to “No” and save changes. Note the value in the Management URL field, which by default is "/comment-subscriptions/".
![Disable Virtual Page](http://datasoftengineering.com/wp-content/uploads/2015/08/005.png)
* Go to WP admin > Pages > Add New and create a page called “Comment subscriptions”, the permalink should be comment-subscriptions (or whatever you have specified in the StCR settings).
* As the content of that page just add the shortcode [stcr_management_page]
* You can see the page URL and test the new management page by trying to subscribe to a post (10 & 11).

![StCR link](http://datasoftengineering.com/wp-content/uploads/2015/08/008.png)

* Link on the browser (12)

![Manage subscription Real Page](http://datasoftengineering.com/wp-content/uploads/2015/08/009.png)

If you follow these steps you should be able to add StCR to any WordPress Theme. If this didn't work for you, please check the permalink structure in your WordPress dashboard's Settings - Permalinks page. You may need to edit the Management URL in the StCR settings page to correspond to the syntax used by your website.

If you find a bug on this Wiki Article we are happy to hear from you.

<a name='StCR-Link'>

## StCR Clickable Links.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/eFW-2NIRzBA

<a name='StCR-Management-Message'>

## StCR Management Message.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/yRxOY8yq_cc
