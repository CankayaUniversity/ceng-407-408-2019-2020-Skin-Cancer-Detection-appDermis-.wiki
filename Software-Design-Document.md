# Software Design Document


# 1. Overview 

This document ensures the software design descriptions for the purpose of AppDermis application project. This document is prepared according to the “IEEE Standard for Information Technology– Systems Design – Software Design Descriptions – IEEE 1016 –2009”. This software design document provides the details of how the AppDermis software should have been done. The further particulars are offered by using graphical notations such as viewpoints, use case models, sequence diagrams, class diagrams, object behavior models and alternative supporting design knowledges.

## 1.1 Scope 

Software Design Document (SDD) is for a ground level system which will work as a evidence of notion for the usege of building a system the supplies a ground level of functionality to represent applicability for wide scale production usege. Software Design is centered on the ground level system and crucial sections of the system. For this certain Software Design Document, the center is placed on generation of the documents and changes of the documents. The system will be used in association by other pre-actual systems and will be formed usually of a document interplay appearance that abstracts document interactions and usage of the document objects.

## 1.2 Purpose

Software Design Document (SDD) is for a ground level system which will work as a evidence of notion for the usege of building a system the supplies a ground level of functionality to represent applicability for wide scale production usege. Software Design is centered on the ground level system and crucial sections of the system. For this certain Software Design Document, the center is placed on generation of the documents and changes of the documents. The system will be used in association by other pre-actual systems and will be formed usually of a document interplay appearance that abstracts document interactions and usage of the document objects.

## 1.3 Intended audience

In contradicton of the Software Requirements Specification (that is written for the purpose of client and user), most of this Software Design Description is written for engineers and designers or researchers who want to change and/or extend the existing reference implementation. In this way the Client is not going to be among the intended audience for this document, which is:
* Team
* Supervisor
* Auditors and Reviewers

## 1.4 Conformance 

# 2. Definitions

| **Term** | **Definition**| 
| --- | --- |
|User|Person interacting with the app|
|Database|Gathering all the information to be used in the application|
|SDD|Software Design Description|
|SRS|A document that entirely defines whole functions of a proposed system and the limitations under which it must operate|
|Class Diagram|Describes the structure of a system|
|Use-case Diagrams|Illustrates the relationships between use cases|
|UML|Standardized modeling language that enables developers to delivers, visualize, configure and determine the structures of a software system|
|Function|Identifies data elements that form part of the internal entity|
|Application|Program running on computers or on the phone|
|IEEE|Institution of Electrical Engineers|

# 3. Conceptual model for software design descriptions 
 For that document, we are going to use conceptive pattern for the SDD. Conceptive pattern mostly clarifies the source in that SDD has prepared and how it is going to be used. We planned to use multi-layered system architecture. Thus, it is going to be much easier to apply to the project and join feasible future attributes.

## 3.1 Software design in context
 We planned to use object-oriented approach and multi-layered system architecture. Thus, we will increase to project implementation, adaptability and portability. Layers will assistant the modularity, safety and adaptability of the software. Using object-oriented design and multi- layered architecture will improve portability and unity among supplementals.

## 3.2 Software design descriptions within the life cycle
 The key software life cycle product that drives this software design is the SRS we have prepared. The requirements in the SRS document (interface, functional, nonfunctional and logical database requirements) specify the design of the project.

# 4. Design description information content

## 4.1 Introduction 
 Software Design Description of the AppDermis gives information about how AppDermis will be designed and implemented. This section will include information about SDD identification, identified design stakeholders and design concerns, selected design viewpoints with their type definitions of its allowed design elements and design languages, design views, design overlays and design rationale.

## 4.2 SDD identification
 This document is a first version of System Design Description for this project. This SDD report prepared based on created using Github. Draw.io and Github's markdown is used for drawing diagrams. In the first section an overview of SDD is given. Scope of the SDD report refers to the section 1.1, Purpose of the SDD report refers to section 1.2 and Intended Audience of this document refers to section 1.3. For design conceptual model for software design descriptions refer to the section 3. Lastly, for the design viewpoints including context, composition, logical, information, patterns use, interface, interaction, state dynamics and resource viewpoints refer to the section 5.

## 4.3 Design stakeholders and their concerns
 In AppDermis, design stakeholders are the developer team of AppDermis and their advisors. Our design stakeholders are the people who know and understand software development and our stakeholders are the part of the development. Our stakeholders’ concerns are listed below:

*  The implementation should be safe, secure, maintainability and open to future changes.
*  The interface shall be easy to read and use.
*  The desired results should be obtained from the developed system.
*  Database should be simple and efficient.
*  New features will be adapted into AppDermis, so software must be proper for it.

## 4.4 Design views
 In this SDD, for representing the diagrams of view, UML is used. Design views  are design rational, contextual, composition, interface, logical and interaction views. These design views a are explained in chapter 5.

## 4.5 Design viewpoints 
 There are three viewpoints that are used in this project which are context, composition and interaction viewpoints. These viewpoints are explained detailly with UML diagrams in section 5.

*  Context viewpoint defines the relationships, dependencies, and interactions between the system and its environment (the users, systems etc ).
*  Composition viewpoint describes the way the design subject is structured into constituent parts and establishes the roles of those parts.
*  Interaction viewpoint defines strategies for interaction among entities, regarding why, where, how, and at what level actions occur.

## 4.6 Design elements
 The main design elements are entities, attributes and some other member associated with communication and relations between modules and user of our project. These main design elements are defined inside the related viewpoints in detail in chapter 5.

## 4.7 Design overlays 

The essential factors to explain design choices in appdermis is simplicity and sustainability. The features will add in the future so appDermis is designed with this vision. appDermis developers document process of development so new developers can understand and modify or add features easiliy.

## 4.8 Design rationale
 The software  has to be designed in a way that future models and features can be added and current models can be changed and updated independently. The object oriented design helps to classify the objects of the software so that a new object can easily be added to design or an existing component can be easily deleted.
 Developers of the system has to use comments in their code frequently, so that in the future other developers may understand code and the structure of the system. Also, while writing the code, function and variable names are intentionally chosen to specify what they do. Thus, their functionalities can be understood easily in future.
While designing the database of the system, tables are created according to both ER Diagram and class diagram, shown in Section 5, in order to synchronize the database and models.

## 4.9 Design languages
 In this project, Unified Modeling Language (UML) is selected as a part of design viewpoint and it will be used for clarifying design viewpoints.

# 5. Design viewpoints 

## 5.1 Introduction 

In this chapter, the viewpoints of the appDermis is explained in detail. UML diagrams will be used (Use case Diagrams, Class Diagrams, Sequence Diagrams, State Diagrams etc.). There is 13 viewpoints for our projects.
* Context viewpoint
* Composition viewpoint
* Logical viewpoint
* Dependency viewpoint
* Information viewpoint
* Patterns use viewpoint
* Interface viewpoint
* Structure viewpoint
* Interaction viewpoint
* State dynamics viewpoint
* Algorithm viewpoint
* Resource viewpoint


## 5.2 Context viewpoint

### 5.2.1 Design Concerns
  
The main service category releated to system which is User. Users
are people who will use the application.

### 5.2.2 Design Elements

User and actions are design entities for application. As you can see, use case diagram is showed with whole functions.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/designelements.jpg?raw=true)

* **5.2.2.1 Sign in**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/signIn.png?raw=true)

| **Use Case Number** | **1**|
| --- | --- |
| **Use Case** |Sign In |
| **Summary** | User can sign in to the application. |
| **Actor** | User |
| **Trigger** | Sign In Button |
| **Primary Scenario** | User will enter the appplication. If user didn't sign in before, opening page will be SignIn page. After entering email and password, user will be redirected to profile page.|
| **Alternative Scenario** |No alternative scenarios. |
| **Exceptional Scenario** | Wrong e-mail and password combination or wrong e-mail format. |
| **Pre-Conditions** | User must register before trying to signing in to the system. |
| **Post-Conditions** |User will be redirected to her/his profile. User can use every function of the system after signing in.  |
| **Assumptions** | User must be connected to the internet.  |

* **5.2.2.2 Sign up**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/signUp.png?raw=true)


| **Use Case Number** | **2**|
| --- | --- |
| **Use Case** |Sign Up |
| **Summary** | User can sign up to the application |
| **Actor** | User |
| **Trigger** | Sign Up Button |
| **Primary Scenario** | User will enter the application. In the sign in page there will be a button for sign up page. After filling his/her information, user can sign up if he/she didn't sign up before.   |
| **Alternative Scenario** | No alternative scenarios.  |
| **Exceptional Scenario** | Email address is already taken or password dosen't meet the standards. |
| **Pre-Conditions** | No pre-conditions.  |
| **Post-Conditions** | User can sign in to the application.  |
| **Assumptions** | Valid e-mail address. |


* **5.2.2.3 Logout**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/logout.png?raw=true)


| **Use Case Number** | **3**|
| --- | --- |
| **Use Case** |Logout |
| **Summary** | User can logout from the application.  |
| **Actor** | User |
| **Trigger** | Logout button in the Profile. |
| **Primary Scenario** | After signing in, user can log out from her/his profile.  |
| **Alternative Scenario** | No alternative scenarios.  |
| **Exceptional Scenario** | No exceptional scenarios. |
| **Pre-Conditions** | User must sign in to the system.  |
| **Post-Conditions** | User will be redirected to Sign In page. |
| **Assumptions** | User has sign in to the system.  |

* **5.2.2.4 Edit Profile**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/editprofile.png?raw=true)

| **Use Case Number** | **4**|
| --- | --- |
| **Use Case** |Edit Profile |
| **Summary** |  User can edit his/her informations.|
| **Actor** | User |
| **Trigger** | Edit button |
| **Primary Scenario** | User must register then login to system. |
| **Alternative Scenario** | None. |
| **Exceptional Scenario** | 1. Not registered user. |
| **Pre-Conditions** |  User must login to the system.|
| **Post-Conditions** | User will edit the information. User Profile will be updated. |
| **Asumptions** | User must be connected to the internet. |

* **5.2.2.5 Take Photo of Lesion**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/takephoto.png?raw=true)

| **Use Case Number** | **5**|
| --- | --- |
| **Use Case** | Take Photo of Lesion |
| **Summary** |  User can take photo of suspicious lesion then see the risk range about lesion. | 
| **Actor** | User |
| **Trigger** | Camera button |
| **Primary Scenario** | User must login to system. |
| **Alternative Scenario** | None. |
| **Exceptional Scenario** | 1. Not entered user. |
| **Pre-Conditions** |  User must login to the system and push camera button. |
| **Post-Conditions** | Photo is saved in the album then system calculates the cancer risk of the lesion. |
| **Asumptions** | None |

* **5.2.2.6 Add Photo to Album**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/addPhotoToAlbum.png?raw=true)


| **Use Case Number** | **6**|
| --- | --- |
| **Use Case** |Add Photo To Album |
| **Summary** | Every lesion has its own album. User can photos to album.  |
| **Actor** | User |
| **Trigger** | Add To The Album button appears when a new photo is taken.  |
| **Primary Scenario** | User signs in to the application. Every lesion has its own album. After taking a new photo, user can add photo to its album.|
| **Alternative Scenario** |No alternative scenarios. |
| **Exceptional Scenario** |No albums was created before for that lesion. In this case application will create a new album. |
| **Pre-Conditions** | User must take the photo of the lesion. There must be an album to save the photo.|
| **Post-Conditions** | User will be redirected to the camera.  |
| **Assumptions** | User added right photo to right album.  |


* **5.2.2.7 Analyze Lesions**


![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/analyze.png?raw=true)


| **Use Case Number** | **7**|
| --- | --- |
| **Use Case** | Analyze Lesions |
| **Summary** |  If user wants to make a comparison, user must have previous photos of the lesion in the album or must take a new photo to analyze. | 
| **Actor** | User |
| **Trigger** | Analyze button |
| **Primary Scenario** | User must take photo or have previous photos. |
| **Alternative Scenario** | User accesses the album then select a photo to analyze. |
| **Exceptional Scenario** | None. |
| **Pre-Conditions** | 1. Login is required. 2. User must access analyze lesion part by button. |
| **Post-Conditions** | None. |
| **Asumptions** | None. |


* **5.2.2.8 Check For Results**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/checkResults.png?raw=true)

| **Use Case Number** | **8**|
| --- | --- |
| **Use Case** |Check For Results |
| **Summary** | User can check for analyze results. |
| **Actor** | User |
| **Trigger** | User enters the check for results tab and enters the check for results button. |
| **Primary Scenario** | User enters the check for results tab. Results will be showed in 2 different ways. User can check for album results to see the development of a lesion or check for only one photo results. Also user can see the history of album. |
| **Alternative Scenario** |No alternative scenarios.  |
| **Exceptional Scenario** |If no analysis done before,user can not check for any result.|
| **Pre-Conditions** | Analyze |
| **Post-Conditions** | No post conditions.  |
| **Assumptions** | User analyzed at least 1 photo to check for results. |

* **5.2.2.9 Create Album For Each Lesion**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/createAlbum.png?raw=true)


| **Use Case Number** | **9**|
| --- | --- |
| **Use Case** |Create Album For Each Lesion |
| **Summary** | User must create an album for each lesion to see the development of that lesion. |
| **Actor** | User |
| **Trigger** | Create an album button at the Albums tab. |
| **Primary Scenario** | User enters the Albums tab. Pushes the Create an Album button. |
| **Alternative Scenario** | User can create a new album for a new photo after taking the photo if there is no album created for that lesion.  |
| **Exceptional Scenario** | No exceptional scenarios. |
| **Pre-Conditions** | User must login.  |
| **Post-Conditions** | After creating the album, user can add photos to the album. |
| **Assumptions** | Individual albums created for same lesion's photos.  |


## 5.3 Composition viewpoint

### 5.3.1 Design Concerns

In this part, composition viewpoint will assist software process easily. There are three essential components in this software as you can see 5.3.2 Design Elements Part. 

### 5.3.2 Design Elements 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/deploymentDiag.png?raw=true)

* Design Entities: The main components in system; database, application server and android application. 

* Application Server: Establishing connection between application and database. 

* Design Attributes will discuss next chapters. 

## 5.4 Logical viewpoint

### 5.4.1 Design Concerns

In this part, enire classes and relations are identified in detail. The main purpose is to explain and clarify appDermis system design. Complete class diagram includes classes and their relations. Entire classes and methods/fields are explained.

**5.4.2 Design Elements**

* **5.4.2.1 Class Relations**

There are four classes; user, photo, analyze and album and they are related to each other. The class diagram includes only essential classes, on the other hand there are trivial classes. However these classes are not shown because of clarity.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/classdiagram.jpg?raw=true)


**5.4.2.2 User Class**

| **Method/Field** | **Definition**|
| --- | --- |
| **int userid** |Unique id for each user.|
| **string name** |User's name.|
| **string surname** |User's surname.|
| **string email** |Email of the user.|
| **string gender** |Gender of the user.|
| **string skincolor** |User's skin color.|
| **date birthdate** |Birthdate of the user.|
| **string getNameSurname()** |Returns name and surname|
| **string getSkinColor()** |Returns the skin color|
| **string getGender()** |Returns the gender.|

**5.4.2.3 Photo Class**

| **Method/Field** | **Definition**|
| --- | --- |
| **int photoid** | Unique id for each photo|
| **blob photo** | Photo of a lesion.|
| **date datetime** |Date of the photo.|
| **int userid** |Photo belongs to this user.|
| **int albumid** |Photo belongs to this album.|
| **blob getPhoto()** |Returns the photo.|
| **date getDate()** |Returns the date for that photo.|

**5.4.2.4 Analyze Class**

| **Method/Field** | **Definition**|
| --- | --- |
| **int resultid** | Unique id for each result |
| **float accuracy** | Accuracy of the results |
| **int photoid** |Results are belong to this photo|
| **string algorithmresults** |When the all machine learning algorithms run, results will be here.|
| **string getAlgorithmResult()** |Returns the results.|
| **float getAccuracy()** |Returns the accuracy.|




**5.4.2.5 Album Class**

| **Method/Field** | **Definition**|
| --- | --- |
| **int albumid** | Unique id for each album |
| **int photoid** | Photo id of the photo that belongs to this album|
| **int resultid** | Result id of the result that belongs to this album|


## 5.5 Dependency viewpoint 

Dependency viewpoint explains dependencies and relationships between system design component. 

### **5.5.1 Design Concerns**

Defining dependencies of application and determining which subsystems are depends on other subsystems. It helps deciding the priorities in design entities.

### **5.5.2 Design Elements**

Design Entities: Application server, database server and the client.
Design Relationships: Each entities are related each other, application server is between the database and client.

### **5.5.3 Example Languages**
 
You can see the diagram in section 5.3.2.

## 5.6 Information viewpoint

### 5.6.1 Desing Concerns 

In this section, data management of the application and data structure will be shown. ER diagram is used. Design entities in this diagram are our tables. There are data types, data items, and extra information about data in every table. Design relationships are displayed with connections. Connections between tables show us how these tables are related to each other (one to one or one to many).

### 5.6.2 Desing Elements

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/Basic%20Database%20ER%20Diagram%20(Crow's%20Foot)%20-%20Basic%20Database%20ER%20Diagram%20(Crow's%20Foot).png)

## 5.7 Patterns use viewpoint 

In appDermis server-client design pattern is used so the software reusable. The server-client design pattern is consisted two component client and server. The server listens to request from client and provide services.

## 5.8 Interface viewpoint

### 5.8.1 Design Concerns

This viewpoint shows users how to use appDermis application. Every interface of the application has its own prototype and description. This will be very helpful for users and developers.

### 5.8.2 Design Elements

#### 5.8.2.1 Welcome Page

After downloading and entering the application, the user will see this tab first. This page will consists of information about the application. And for the users who want to use the application, there will be 2 options: Sign up and Sign in. It will be redirected to the next page, depending on the user's choice.

![welcome page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/1.1-welcome.png) 

#### 5.8.2.2 Sign Up Page

In this page, the user can sign up to the system by entering some personal information. After signing up, the user can edit, change or add information to his/her profile page.

![sign up page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/2.1-sign%20up.png)

#### 5.8.2.3 Sign In Page

In this page, the user can enter the application by entering his/her information if she/he is already signed up.

![sign in](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/3.1-sign%20in.png)

#### 5.8.2.4 Profile 

In this page, the user can see personal information, edit information or add more information to make our analysis better. Also, there will be an analysis history for the user's lesions. 

![profile](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/6.1-profile.png)

#### 5.8.2.5 Camera

The user will take his/lesion photos in this page. The camera will be activated when the user wants to take a new lesion photo. After every photo is taken, the application will ask user which album to save it.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/5.1-camera.png)

#### 5.8.2.6 Albums

Every lesion will have a specific album. So we can check how much it has changed. And every album will store statistical information about the lesion. When you click the album, you will be able to see information and lesion photos.

![albums](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/4.1-albums.png)

#### 5.8.2.7 Analysis

In this page, users can choose one of the albums or one of the lesion photos and analyze them. After clicking the analyze button, user will be redirected to the results page.

![analysis](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/7.1-analyze%20and%20check%20for%20results.png)

#### 5.8.2.8 Check For Results

This page contains information about all analyzed albums and lesions. Results will be showed in graphs, diagrams and also there will be a written explanation. If there is a risky situation, the application will notify the user for a doctor appointment.

![results](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/8.1-results.png)


## 5.9 Interaction viewpoint

### 5.9.1 Design Concerns

Sequence Diagram is used to show communication between objects.

### 5.9.2 Design Elements

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/sequence.jpg?raw=true)

## 5.10 State Dynamics Viewpoint 

### 5.10.1 Design Concern

The user starts the application, user is redirected sign up page. User can sign up if he/she has an account. When the user signs up the application, he/she can reach various feature of application.
 
### 5.10.2 Design Elements

Design entities and design relationships are observed with the state transition diagram particularly in the section bellow. 


### 5.10.3 Example Languages

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/stdiagram.jpg?raw=true)







## 5.11 Algorithm viewpoint

Algorithm viewpoint is not available.

## 5.12 Resource viewpoint 

Resource viewpoint is not available.



