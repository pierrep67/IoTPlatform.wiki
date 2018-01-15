# How to install the Web Application

## Step 1: Install EasyPHP

First thing first, before installing our Web App, you must install EasyPHP (others like XAMP, WAMP, etc. can work too, but here, we’ll be using EasyPHP.)
You can download it on its website: http://www.easyphp.org

![](https://zupimages.net/up/18/03/i57y.png) ![](https://rlv.zcache.com/easyphp_logo_classic_round_sticker-ra07cda5fa7554dda849862b8a4c48897_v9waf_8byvr_324.jpg)
 
Then, you can just launch the installation and follow what it asks you to do. Actually, it is pretty simple!
Right after that you can discover what the folder we provide you contains. You can see two different compressed files: One .zip and one .sql.zip
The first one contains the php part of the Web App and the second one contains the database.


## Step 2: Unzip/copy the Web App

Once you discovered what was in that folder, take the .zip and unzip it (thanks to 7zip or another tool) sending it to the right folder. That folder is communicated by the Dashboard of EasyPHP just like in the screenshot:

![](https://zupimages.net/up/18/03/uyke.png)


Don’t forget to create a proper folder!

![](https://zupimages.net/up/18/03/24ns.png)

## Step 3: Create a new database

Once you place the php part in the right place, we have to take care of the database. Open phpMyAdmin thanks to the dashboard.

![](https://zupimages.net/up/18/03/swyw.png)
 
Once it is opened, click on “new database”:

![](https://zupimages.net/up/18/03/hnhu.png)
 
And then give it a name (choose wisely!)

![](https://zupimages.net/up/18/03/rh6n.png)


## Step 4: Import the database

Obviously, now we need to import the structure of the database. In order to do that, click on Import ![](https://zupimages.net/up/18/03/olse.png)
Choose the .sql.zip file and confirm the choice: See following screenshots:

![](https://zupimages.net/up/18/03/x9mp.png)
![](https://zupimages.net/up/18/03/6om9.png)
 
Now the structure is ready to receive all the data from the sensors and etc.


## Step 5: Retrieve your IP address

In order to do the final step, you’ll need to retrieve your own IP address. If you don’t know how to do this: Don’t panic. I can show you the way!
You must open the prompt, to do so, type “cmd” on the “Search Windows” on your taskbar.

![](https://zupimages.net/up/18/03/b4u4.png)

Open it and type “ipconfig”. And you’ll get this:

![](https://zupimages.net/up/18/03/lcbk.png)

Then look for your kind of connection and the line called “IPv4 Address”. This is the IP Address that you need! So write it down somewhere.


## Step 6: Configure EasyPHP

Now that you have your own IP address, you need to configure a file of EasyPHP to make the Web App reachable from any devices by distant.
The file is called “httpd.conf”. You can find it by going to the EasyPHP folder (Usually in C:\\Program Files (x86)\EasyPHP-Devserver-xx.x\) and using the searching tool:

![](https://zupimages.net/up/18/03/zvfw.png)

You can open it with the classic notepad but I’d recommend using at least Notepad++. I think it is a better environment to edit such a file.

Once it is open, look for the line that says “Listen 127.0.0.1:80” And add right below it: “Listen IP:80”. So if your IP address is for example 192.168.1.23, then you will add “Listen 192.168.1.23:80”.
![](https://zupimages.net/up/18/03/m9n7.png)

Then go for the line that says “Allow from 127.0.0.1” and replace it by “Allow from all”.
![](https://zupimages.net/up/18/03/f9y4.png)
 
## Step 7: Let your computer turned on

As you can read on the title, the computer must stay on! Indeed, if the computer shuts down, the server will be no longer available, so it is quite important!

![](http://1.bp.blogspot.com/-RhiHcsOeFFM/UeKrzJ4H4BI/AAAAAAAAQzI/dVl-YrgQZQI/s640/Funny-HD-Wallpaper177.jpg)