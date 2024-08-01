Documentation for developer of Townsquare:

This documentation should help you to fully understand the structure and components of townsquare. Goal is to make issue-solving and the development of new feature easy and that the changes fit in the rest of the programs logic, so that townsquare stays coherent and understandable for the future.
This documentation is divided into the following sections:

### 1. Overall structure
Townsquare is designed as a lightweight plugin, that collects information that is already stored in the database. The information is processed by the townsquareevents class and the contentcontroller builds "letter"-objects, that are then rendered and shown to the user. 
The core structure looks like this:
![](/home/tamaro/Documents/Uni/Learnweb/townsquaredoku/klassendiagram_simple.png)



***
### 2. Communication and how data is processed

***
### 3. Detailed explanation of single components
#### Townsquareevents and contentcontroller class
These two classes are the core of the plugin. 

#### Letter classes and orientation marker
#### Database structure
#### Lib and Locallib
#### Mustache templates
#### Javascript and external services
#### Settings
#### Privacy provider
#### Tests

***
### 4. Personal advice:
* General programming logic
* How to add new features
* How to debug


