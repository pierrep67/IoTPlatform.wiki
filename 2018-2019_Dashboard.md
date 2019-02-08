## Notes
Any of the following texts have been opened with the text editor SublimText. Any constated difference in the text highlighting between the screenshots within this document and the code on your own device might come from it.

# Code interactions

To have a quick overview of the interactions between the different files, the scheme just under might help.
![](https://zupimages.net/up/19/06/dmvy.png)
_Picture 1: Links between the files_

First of all, the first page is **index.php**. This page get javascript data from the different .js files.
Then, it will call **graph.php** which is the main page. This page will as well get javascript data from the different .js files.
To show data, the main page requires to include **getBDD.php** which will then, via PDO, fetch information from the database.

For more indepth explanations, please follow the guide to the appropriate section.


# Code explanation
### _getBDD.php_
![](https://zupimages.net/up/19/06/t0hh.png)

This function is used to create the connection to the database. It also uses a try/catch to ensure the PDO is well done.
graph.php
**$_POST** are used to get the information sent to the webpage while accessing it and the **isset** ensures the existence of such information.

The 2 **while** loops are used to transform the newly received information into an understandable format for the website.

The function **getColors** is used to... get colours.

Then, is the **html** part of the code.

### _index.php_
All of this page is in html.

### _Justgage-1.2.2 and .js files_
It is a JavaScript plugin consisting in 2 .js files (namely justgage.js and raphael-2.1.4.min.js) used to generate and animate gauges.
The other .js files don't require to be understood, they are basically used for the webpage.

### _.html files_
Html files are pretty straightforward and don't have any particular difficulties.
To better understand html files, please open it on a web browser, right-click the page and select **Inspect**. With this tool, every part of the code will be splitted into parts and one can see its purpose on live on the webpage.

## Old versions
### _API – array.php_
![](https://zupimages.net/up/19/06/mr07.png)

This file consists in a curl command line used for getting or sending files using URL syntax.
How it works is pretty straightforward:
1.	Any curl has to be initialized using: _$curl = **curl_init()**_;
2.	One has to define _**curl_setopt**_ options. There are lots of possible options, we used 3 of them:
1.	CURLOPT_RETURNTRANSFER: is an option which, if true, tells curl to return the string instead of printing it out.
2.	CURLOPT_URL: corresponds to the URL the curl is sending the request to.
3.	CURLOPT_USERAGENT: sets the HTTP user-agent header. It is not mandatory to define it.
Note: We have made the choice to store the information in an array (curl_setopt_array). That behaviour is not mandatory for a curl function.
3.	The curl session has to be initialized using: $resp = _**curl_exec($curl)**_;
4.	The next step is simply closing the curl session: $resp = _**curl_exec($curl)**_;

API – data.php
![](https://zupimages.net/up/19/06/nraw.png)

First of all, the file includes the database created in pdo.php.
Then, every information are chosen from the room with the **prepare** and **execute** functions.
Finally every information are stored in data and returned to the response.




