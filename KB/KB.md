Our Knowledge Page(KB) page includes information to walk you through the plugin settings and stuff.

1. <a href ="#Install-New-Release">Installing a new StCR release.</a>
2. <a href ="#Update-StCR">Updating StCR.</a>
3. <a href ="#Real-Page">Create a Real Management Page.</a>
4. <a href ="#StCR-Link">StCR Clickable Links.</a>
5. <a href ="#StCR-Management-Message">StCR Management Message.</a>

<a name='Install-New-Release'>
### Installing a new StCR release.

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
#### NOTE
You can be notify of any Pre Release version by subscribing on this link: http://eepurl.com/biCk1b

<a name='Update-StCR'>
### Updating StCR.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/Lb6cVx2bBU8

<a name='Real-Page'>
### Create a Real Management Page.

Depending on what other plugins you are using, you may need to manually create a real page in Wordpress, that the StCR plugin will use as its public "management" page. In order to create the page, follow these steps:

* Make a copy of your template's page.php see number 1, and renamed it like subscribe.php, see number 2

![Creating Template](http://behstant.com/blog/wp-content/uploads/2017/12/SUBSCRIBE_COPY.png)
* Open it with notepad and add the following code at the very beginning (4):
```php
<?php 
/* Template Name: Subscribe To Comments */
if (isset($wp_subscribe_reloaded)){ global $posts; $posts = $wp_subscribe_reloaded->stcr->subscribe_reloaded_manage(); } 
?>
```

![Adding StCR code](http://datasoftengineering.com/wp-content/uploads/2016/01/template.png)
* Set the corresponding option under `Settings > Subscribe to Comments > Management Page > Virtual Management Page` to Disabled(5).

![Disable Virtual Page](http://datasoftengineering.com/wp-content/uploads/2015/08/005.png)
* Create a new page in wordpress and choose the template you created earlier in this process from the dropdown menu (6);

![Creating Page from Template](http://datasoftengineering.com/wp-content/uploads/2015/08/006.png)
 the permalink (8) of this page should match what you have in the corresponding option, in the StCR plugin.

![Permalink Structure](http://datasoftengineering.com/wp-content/uploads/2015/08/007.png)
* Make sure that if you have the Manage URL to /?page_id=999999 Change it to your new created page ID, or if you use a different permalink to that name. On this example our Permalink structure is the Category (9) that we will name it manage-subscriptions and the page name (10)

![Permalink Structure on StCR](http://datasoftengineering.com/wp-content/uploads/2015/08/007-2.png)

* You can see in your page the link with the new created URL (10 & 11).

![StCR link](http://datasoftengineering.com/wp-content/uploads/2015/08/008.png)

* Link on the browser (12)

![Manage subscription Real Page](http://datasoftengineering.com/wp-content/uploads/2015/08/009.png)

If you follow this steps you should be able to add StCR to any WordPress Theme. If you find a bug on this Wiki Article we are happy to hear from you.

<a name='StCR-Link'>
### StCR Clickable Links.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/eFW-2NIRzBA

<a name='StCR-Management-Message'>
## StCR Management Message.

To help you with a more visual experience on this process I have uploaded a video, so check the link below:

https://youtu.be/yRxOY8yq_cc
