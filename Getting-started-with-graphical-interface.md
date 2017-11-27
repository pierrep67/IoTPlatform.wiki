This document’s aim is to show people, who wants to make their own page, the right attitude to have. It will happen in 5 steps.

# Step 1: Clear your mind

Before coding, you need to get a clear idea of what you want. And in order to do that, there’s still no better option, in my opinion, than a good old paper and a pencil. But some people can use other solutions such as PowerPoint, Photoshop, InDesign, etc.

But what will there be on that paper? Actually, it will be a simple sketch of the visual and the content that will be in that website. But of course, it won’t be the only thing that will be written on that paper: You need to visualize why people would go on your website, on what purpose and obviously, what will be in that website.
In order to simplify the process, we’ll get focus on the index page. In our case, our page will look like a simple dashboard to monitor the temperatures of a school.


![Figure 1: Here as you can see, I made put some ideas on paper](C:/Users/Alex/Documents/ECAM/Semestre5/ProjetIoT/Images/Brouillon.png)
 


# Step 2: Choose your tools!

If you want to have a web page that is suitable for eye standard, you will need two tools which are the following:
* Font awesome
* Bootstrap
These tools exist in order to easily create nice designs. 
Font Awesome is a library which contains hundreds of icons that you can implement. With this you won’t need to search for icons design and try to integrate it in your code.
Bootstrap is also a library but this one helps you design dynamic, responsive and structured web pages. In our example we used Bootstrap to have our grid view on our main page.
Here is the documentation about the grid system of Bootstrap from the official website: https://www.w3schools.com/bootstrap/default.asp.

![](http://marketplace.intelledox.com/wp-content/uploads/edd/2017/01/Bootstrap.png) ![](https://www.vectorlogo.zone/logos/font-awesome/font-awesome-card.png)

  

# Step 3: Make a basic HTML skeleton

For you basic HTML5 webpage structure, you will need to:
* Declare the document type with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\1.png)
* Define the character coding with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\2.png) so the web browser will be able to read your document
* Define the width of the viewport with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\3.png) this command exists to optimize the website for mobile and to avoid zoom/horizontal scroll
* Define the title of your page with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\4.png)
* Include links to CSS file and others library (such as Bootstrap and Font awesome) with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\5.png)

Those lines are what you need to write down before diving into writing the structure of your webpage.



# Step 4: Top bar content & Main Side Menu

Now, you need to structure your header. In our case, we want to have a top bar with a bar tooltips logo in the left corner followed by our “logo” and in the right corner a logout button.
So let’s open the header ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\6.png)

Now, let’s proceed from left to right:
* The bar tooltips icon in the left corner ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\7.png)
    * “Fa fa-bars tooltips” is the command that will find the icon from the Font Awesome (fa) library
* Followed right after by our logo ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\8.png)
* And finally the logout button in the right corner ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\9.png)
The top bar content is done; it’s time now for the sidebar menu.

In our Sidebar we want the logo and the name from the school on top and then the list of features that we will access from the sidebar. Some features must be able to hide a list of other features so we will use the nav-collapse and nav-accordion function the library Bootstrap.
Let’s begin creating the structure of the sidebar 
 ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\10.png)

   And now from top to bottom:
* The logo from the school with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\11.png)

* The name from the school with  ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\12.png)

* The Dashboard feature with ![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\13.png)
	* Repeat for other features and for a more user friendly interface change of icon each feature.

The sidebar basic structure is complete.


# Step 5: Main content

In order to put the square as we want on the page, we can use bootstrap which has a simple system to place all the elements where we want to.
    Basically, Bootstrap creates a grid so that we have the power of placing any element wherever we want just as in the illustration:

 ![](https://user.oc-static.com/files/373001_374000/373714.png)

However, we must be careful because if two different heights in different column but in the same row, the row will take the height of the bigger element just like below:

 ![](https://user.oc-static.com/files/421001_422000/421571.jpg)

I highly recommend checking on this website in order to quickly use the grid system: https://getbootstrap.com/docs/4.0/examples/grid/

Once you’ve got the base you’ll be able to put whatever you want in it! Congratulation!
![](C:\Users\Alex\Documents\ECAM\Semestre5\ProjetIoT\Images\14.png)