![](https://www.rtaautomation.com/wp-content/uploads/opcualogo.png)
# Introduction

OPC-UA or OPC Unified Architecture, is an open-standard architecture developed to improve and expland interoperability standards in the Industrial Automation Industry. 
It is designed for exchanging information and increasing the accessibility of data by re-use information stored in a common object. With an OPC-UA we can increases the interoperability with other platforms and improves the security by providing a way between clients and servers without relying on Microsoft DCOM. Moreover the OPC-UA permit secure connections through firewalls and over VPN connections.

![](https://www.novotek.com/images/solutionpages/Kepware_solutionpages/2015_OPC_client_server.png)

PLC : Programmable Logic Controller

# Concepts

## Service Oriented 


OPC-UA is based on different logical levels.

### Transport

First we have the transport layer which transform these methods into a protocol, in other words in this layer data are serializes/deserializes and then transmits over the network its work with two TCP/IP based protocols one of them is a binary, high performance optimized TCP protocol and the second is a webservice based protocol. But it is possible to have additional protocols that may be added when it is necessary. 

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/Transport%20layer.png)

### Data Modell

OPC Information Model is a Full Mesh Network based on Nodes instead which can additionally transmit all varieties of meta information and diagnostic data. The node can be composed of Variables that can be read or written. Moreover nodes are used for process data as well as for all other types of meta data. Now the OPC contains the Type Model used to describe all possible data type. 

This is an overview of the concept of node :

*![](http://documentation.unified-automation.com/uasdkhp/1.0.0/html/l2uaadrspaceconceptobjectmodel.png)

This is an overview of the concept of address space :

![](http://documentation.unified-automation.com/uasdkhp/1.0.0/html/l2uaadrspaceconceptnodemodel2.png)

### Expandability

In this layer we have different information source also called companion specifications. We have the DI or Device Integration model, it forms a base for further companion specifications like ADI, PLCopen or FDI. These specifications define there own information models. With an ability to verify which of Profiles a server supports the Client can detect whether a server only supports DA (Data Access) functionality or additionally A&C (Alarms and Conditions), HDA (Historical Data Access) , etc. 

Other important features of OPCUA: 
- Service Oriented Architecture using asynchronous request/response paradigm
- Combines all parameter of the "classic OPC" specifications 
- Bulk operations for all access operations 
- Bandwith-friendly for all access operations 
- Redudancy support on client and server side
- Heartbeat for connection monitoring in both directions
- Buffering of data and acknowledgements of transmitted data 
- Lost connections do not lead to data loss anymore


## OPC-UA Services 

OPC-UA defines a fixes set of services with exactly defined parameters and behavior. 

![](https://github.com/pierrep67/IoTPlatform/blob/master/Communication/Images/Services.png)

- SecureChannel Service Set : Establish a secure connection by retrieving endpoint and security configuration. 
- Session Service Set : Create and administrate user-specific connection between application
- Node Management Service Set : If it is permitted it modify the server's address space
- View Service Set : Navigate and follow reference in the server's adress space, search and filter information 
- Attribute Service Set : Read and write attributes of node, especially the value attribute
- Method Service Set : Invoke methods which a server provides at the nodes in its adress space 
- Monitored Item Service Set : Create a set of attributes of nodes to be monitored by the server and for which changes should be reported
- Subscription Service Set: Create, modify or delete monitored items 
- Query Service Set: Perform a filtered search for information in the server's adress space

## OPCUA Software layers

![](http://documentation.unified-automation.com/uasdkhp/1.0.0/html/l2softwarelayers.png)

![](http://documentation.unified-automation.com/uasdkhp/1.0.0/html/softwarelayers.png)

## OPC-UA Security

![](http://opcfoundation.org/wp-content/uploads/2013/04/OPC-UA-Base-Services-Architecture-300x136.png)

UA Security is composed by multiple layer and it contain authentication, authorization , encryption and data integrity by signing but we have a border between application layer and transport layer security.
We have different way to identified an user or operator of an application: password, Kerberos token or user certificate. For each node the permission can be adjusted.  

![X509 Web standard certificates](http://www.ni.com/cms/images/devzone/tut/Figure_2_20120304155911.jpg)

X509 Web standard certificates are used on the client and server side.

# Applications

![](http://www.ni.com/cms/images/devzone/tut/App1.png)