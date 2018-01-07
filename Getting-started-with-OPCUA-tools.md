# Introduction

Here are some tutorial to get started with tools such as UaExpert, UaAnsiCServer, opcua-client and opcua-modeler.

# UaAnsiCServer
## Prerequisites
UaAnsiCServer is a free software which is a free OPCUA demo server. First of all, an account need to be created on [unified-automation.com](https://www.unified-automation.com/).

## Download and installation

The download can be done from [this page](https://www.unified-automation.com/downloads/opc-ua-servers/file/download/details/opc-ua-c-demo-server-v156-windows.html), under the link "Windows - 32 bit (zip, 13.77Mb)"

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Download.PNG)

A zip file will be downloaded, the executable file as to be run to install the software. This is the 1st screen of the installation process : 
![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Install1.PNG)

Now click on _Next_ and accept the license agreement.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Install2.PNG)

Installed components can be selected here, you should tick all of them.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Install3.PNG)

The next step concerns the installation path.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Install4.PNG)

The software is installed and after that, you can choose to open the readme file after the wizard is closed.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Install5.PNG)

## UaAnsiCServer use

UAAnsiCServer can be launched trough the icon on your desktop or the executable file located here _C:\Program Files (x86)\UnifiedAutomation\UaExpert\bin_ , if the installation path has not been modified during the installation.

The following screenshot shows what is displayed after the software is started.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaAnsiCServer-Start.PNG)

You can check what is set on this demo server : nodes, references, methods, endpoint URL.

# UaExpert
## Prerequisites
UaExpert is a free software which is a free OPCUA client delivered with OPCUA client features. First of all, an account need to be created on [unified-automation.com](https://www.unified-automation.com/).

## Download and installation

The download can be done from [https://www.unified-automation.com/downloads/opc-ua-clients/file/download/details/uaexpert-v144.html](this page), under the link "	Windows – 32 Bit (zip, 17.15Mb)"

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Download.PNG)

A zip file will be downloaded, the executable file as to be run to install the software. This is the 1st screen of the installation process : 
![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Install1.PNG)

Now click on _Next_ and accept the license agreement.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Install2.PNG)

Installed components can be selected here, you should tick all of them.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Install3.PNG)

The next step concerns the installation path.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Install4.PNG)

The software is installed and after that, you can choose to open the readme file after the wizard is closed.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Install5.PNG)

## UaExpert use

UAAnsiCServer can be launched trough the icon on your desktop or the executable file located here C:\Program Files (x86)\UnifiedAutomation\UaExpert\bin , if the installation path has not been modified during the installation.

The following screenshot shows what is displayed after the software is started.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start.PNG)

Once the UaExpert is started, a connection to a server can be established by clicking on the server menu and then "Add" item.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start2.PNG)

Under _Custom Discovery_, double click on _Double click to add server_. A popup window appears, in which the endpoit url of the server has to be written.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start3.PNG)

Then the server appears on the list.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start4.PNG)

Double click on it to perform the addition.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start5.PNG)

Then, on the main screen, the server is shown in the tree view. If you right click on it, you can establish a connection between the client and the server.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start6.PNG)

Morevover, you can define a custom configuration if you right click on the server and choose _Properties_.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start7.PNG)

To conclude, you can browse what is defined on the server.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/UaExpert-Start8.PNG)

# FreeOpcUa - Client - GUI

## Prerequisites

This section presents a Graphical User Interface (GUI) for OPCUA client. Sources are available [https://github.com/FreeOpcUa/opcua-client-gui](here).

## Download and installation

To download the files, click on the green button _Clone or download_ and then _Download ZIP_.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/FreeOpcUa-GUIclient-Download.PNG)

Once the file is downloaded, unzip it and execute _opcua-client.exe_

## GUI client - Use

It is a standalone software, no futher installation is required.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/FreeOpcUa-GUIclient-Use1.PNG)

You can write the endpoint url adress and click on the button _Connect_. The connection between the GUI client and the server is set and, you can browse the server tree view and files.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/FreeOpcUa-GUIclient-Use2.PNG)

# OPCUA-Modeler
## Prerequisites

This section presents a Graphical User Interface (GUI) for OPCUA client. Sources are available [here](https://github.com/FreeOpcUa/opcua-modeler).

## Download and installation

To download the files, click on the green button _Clone or download_ and then _Download ZIP_.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/OPCUAmodeler-Download.PNG)

Once the file is downloaded, unzip it and execute _opcua-modeler.exe_.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/OPCUAmodeler-Use1.PNG)

Then a new model can be created.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/OPCUAmodeler-Use2.PNG)

You can import XML file too.

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/OPCUAmodeler-Use3.PNG)

