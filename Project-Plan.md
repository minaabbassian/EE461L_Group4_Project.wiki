### Group Number: 4

### **Team Members:**

Mina Abbassian

Sarah Orsak

James Janecka

Rishi Sharma

### **Project Summary:**
In this project, we will bring together the tools and techniques that we are learning in class to implement a Proof of Concept (PoC) for a web application for a functioning Hardware-as-a-Services system. 

### **Features:**
There are three sections in our project: the User Management Section, the Resource Management section, and the Data Access section. The team will update the wiki as new features are developed. As of now, the features for each section are listed below:  

_User Management_

1. A Sign in Area where users can sign in by providing their userid and password. If a user clicks on New User, display a pop-up that allows them to enter a new userid and password.
1. An area where users can create a new project, by providing project name, description, and projectID.
1. An area where users can choose to login to existing projects.
1. A database where you can save user information and project information.
1. An API to access information stored in the database.
1. Security features to encrypt the userid and password.

_Resource Management_

1. A display area which shows the capacity of the HWSets.
1. A display area which shows the availability of the HWSets.
1. A database where the HW information can be stored and can be retrieved from.
1. A display area which shows how many units of the HWSets a user wants to checkout and later checkin.


_Data Access_

1. A display area (text) which shows a bulleted list of datasets available on the public dataset. 
1. An option to download the datasets as a zip file.

### **Tools and Approaches:**
Below is a description of our preliminary choice of tools. However, through our learnings and continued research it is subject to change if we find another tool that would prove more valuable.
 
_The Front End_

We have decided to use HTML ~~or ReactJS~~ for Frontend development. ~~We are still continuing research into which would be best for us. React components simplify testing greatly and utilizes encapsulation. React is a UI library that lets you create custom components, and it also is JavaScript which our group members have experience with.~~ We have decided to use HTML / CSS as to reduce complexity of the PoC application. 
 
_The Back End_

We have decided upon using Python Flask as our Backend. Because we have previous experience in 422C utilizing Java, we believe that Python presents us an opportunity to learn and develop a new software language and skill. Within Python, we are choosing to use Flask as our web framework as this will be covered in class, it is easier to learn, it has less base code, and it is more explicit than Django’s framework.
 
_The Database_

The database we plan to use is MongoDB. We decided on this because we plan to go over it and learn its features during class, and we believe that it is widely applicable in industry currently. MongoDB allows users to query data without having to be a master in SQL, as well as making it very easy to add or change fields within their document-oriented data model. This will be ideal for us to store username and password combinations, existing and new project names, as well as retrieve or alter them. 
 
_Hosting_

For hosting our web application, we plan on using ~~Google Cloud~~ Heroku. This was recommended by the professor and TAs and offers a free academic/student subscription option. The team gained experience with Heroku in the lab, and decided to use this over Google Cloud.

### **Github Usage:**
We will be using Github as a way to track our progress throughout the project as well as to work simultaneously on the code. We have created preliminary user stories on our project board and will add new ones and update existing stories as necessary. As we make progress we will continuously update the Github Wiki.

### **Conventions:**
As we go through we will be using camel case as our way of defining method names and variables. We will also document and comment our methods and classes for other group members to understand them. 

### **Team Norms:**
The team has established norms for communication and project management.

_Communication_

Our team’s two primary modes of communication are Zoom and GroupMe. The team will hold two weekly Zoom calls on Thursdays from 3:30 - 4:30pm and Fridays from 1:00 - 3:00pm. The team will use GroupMe to ask questions and schedule any other meetings. 

_Project Management_ 

Our team’s two primary modes of project management are Google documents and our Github repository. The team will work on brainstorming ideas and non-software deliverables together in Google documents that will later be transferred to the Github Wiki. In the Github repository, the team will keep track of the progress of our tasks using Project Boards. 


### **Project Schedule:**
The project schedule below will include the work items and deadlines to complete those work items before Phase 2 is due. Once the team begins working on Phase 2, a project schedule for Phase 3 will be added to the wiki.  

_Phase 2 ~~(Due 03/22/2021)~~ (Due 04/09/2021):_

_Work items to be completed by ~~03/03/2021~~:_

1. API Created and Hardware resources stored in Database
    1. Establish Database through MongoDB
    1. Create API
    1. Secure Connection between Python Flask and Database
    1. Create and store hardware resources
1. User Information collected and stored in database
    1. Create UI through React
    1. Make it pretty
    1. Collect User login  information and store in database
    1. Collect user project information and store/retrieve from database

_Work items to be completed by ~~03/22/2021~~ 04/09/2021:_

1. Application hosted on ~~Google Cloud~~ Heroku by a URL
    1. Establish the web application through ~~Google Cloud~~ Heroku
    1. Ensure web application is accessible through a URL
1. Application can retrieve data from datasets and visualize waveforms
    1. Choose 10 datasets
    1. Application can retrieve the data from the datasets
    1. Potentially show data waveforms
    1. Create downloadable datasets
