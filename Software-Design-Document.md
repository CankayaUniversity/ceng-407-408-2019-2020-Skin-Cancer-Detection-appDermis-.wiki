# Software Design Document


# 1. Overview 

## 1.1 Scope 
## 1.2 Purpose 
## 1.3 Intended audience
## 1.4 Conformance 

# 2. Definitions

# 3. Conceptual model for software design descriptions 

## 3.1 Software design in context
## 3.2 Software design descriptions within the life cycle


# 4. Design description information content

## 4.1 Introduction 
## 4.2 SDD identification
## 4.3 Design stakeholders and their concerns
## 4.4 Design views
## 4.5 Design viewpoints 
## 4.6 Design elements
## 4.7 Design overlays 
## 4.8 Design rationale
## 4.9 Design languages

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

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/designelements.jpg?raw=true)

* **5.2.2.1 Sign in**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/signIn.png?raw=true)

* **5.2.2.2 Sign up**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/signUp.png?raw=true)


* **5.2.2.3 Logout**

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Skin-Cancer-Detection-appDermis-/blob/document/logout.png?raw=true)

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
## 5.4 Logical viewpoint
## 5.5 Dependency viewpoint 
## 5.6 Information viewpoint 
## 5.7 Patterns use viewpoint 
## 5.8 Interface viewpoint
## 5.9 Structure viewpoint
## 5.10 Interaction viewpoint
## 5.11 State dynamics viewpoint
## 5.12 Algorithm viewpoint
## 5.13 Resource viewpoint 


