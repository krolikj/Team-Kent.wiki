[Report](https://docs.google.com/document/d/1nYxtFKSkHpUA3MGxy8Xl71iw4tpT-JxpyvPSg6CwWHU/edit?usp=sharing)

[PowerPoint Slides](https://drive.google.com/open?id=0BwJcTcK5PL-iYnZJOHNOb2J6MVk)

[Demo Video](https://drive.google.com/open?id=0BwJcTcK5PL-iQUZTM0VuR1p4dWc)


### Abstract
GV Student Helper is a decision tree based navigation tool for the Grand Valley State University Allendale Campus. It can be adjusted to suit any campus or location within its admin panel. The user answers questions about what they need to find and the website will direct them to the location and display it on the map.

### Technical Summary
GVSU Student Helper is a website. It uses a generic decision tree to determine what the user is looking for and in which building. The idea of the project is to provide an easy way for a user to find places on campus by selecting answers to questions.

After a user start the website, he/she will be asked a question. Each answer can lead to either another question or to a final destination (building). When arriving at the final destination, a marker will be placed on the map that indicate where that building is. 

The main software languages used to develop this product are HTML, JavaScript, PHP and MySQL. The data is stored in a database. The client side will send a request to the server to fill the decision tree, then the client will prompt the user to answer questions until it reach the final destination. The server side will be waiting until receiving a connection. After receiving the connection from a client it will accept the information from the client as queries which will then be used to access the database. Then, the the information required to fill the decision tree will be sent back to the client. 

Google’s Maps API was used to display the buildings within the database. It only requires the coordinates to display the pin where it is needed.


### Problems Encountered
Early on in the project’s development, we struggled with communication with our sponsor. Due to this, we adapted the original project concept of a decision tree to navigate mental health resources into the navigational assistant for the Grand Valley Allendale Campus. This change in course left us relatively a sprint behind everyone else for the duration of the semester. Our group began this project with no web development experience which made getting started difficult. Once we overcame the initial learning curve of HTML, JavaScript, and CSS, we integrated MySQL and PHP which further complicated things but we still managed to achieve most of our goals for features.

The graphical design of the project began in Adobe Dreamweaver which has a convenient preview tool that allows you to see what element you are altering and exactly what you are doing to it. It also has helpful suggestions and autocomplete much like Eclipse does for Java. This was very helpful when adjusting the appearance of the website especially to a complete newcomer to web design. The problem arose when the trial of Dreamweaver expired in the middle of the semester. A replacement software was found in Microsoft Web Expression which can be acquired free from the school’s webstore. It was nearly identical to Dreamweaver except for the all important preview tool. With the integration of PHP and MySQL, Web Expression was unable to render the preview of the homepage, making it difficult to improve its overall appearance.
Further improvements to the website’s function were planned however due to how integrated each of the languages involved were, it became difficult to add certain aspects of the planned features.


### Security
The website’s admin functions are all housed behind user authentication. Usernames and passwords are stored in a separate database. This ensures that the databases containing the items in the decision tree and the locations cannot be altered by unauthenticated users.


### Conceptual Design
_Conceptual Design_ is the manifestation of the designers’ mental modelling of how the application should operate. It dictates how the users interact with the application.

* “GVSU Student Helper” is a website that allows a user to find locations on campus.
* The user answers questions to get to the desired building.
* Admin user can modify questions, answers and buildings.

### Features
* Navigation

   -The user will select answers until reaching the final destination and a marker will appear on the map as shown in figure 1. 
* Login

   -The admin user has the option to login to an existing account shown in figure 2. Figure 3 shows the login screen. You cannot login by pressing submit unless the correct username and password are entered. After the login information is submitted, the user will be taken to the screen in figure 4.

* Add/Delete questions, answers and buildings

   -After login in, the admin user will have the option to add questions, answers or buildings as shown in figures 5-8.

   -Admin will also be able to delete questions, answers or buildings.(figures 9-11)

### Ethical Principles
Our ethical principles were originally chosen with the mental health resources in mind. Being a sensitive and private topic related to health, many of the principles we chose weighed heavily on privacy, human values, authorization, and legality. After our project changed scope, some of the principles became less relevant.

1.03. Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good.

This first consideration still applies to our project. The website was intended to assist the public and as it stands, would not be likely to cause any safety concerns.

3.12. Work to develop software and related documents that respect the privacy of those who will be affected by that software.

Relative to this ethical consideration, our website does not store any information on the part of those who use it, thus keeping their information private.

### Teamwork Reflection
Bryana Craig: I have never taken on a project of this magnitude with a team before so it was a beneficial learning experience. Because of the loss of our sponsor, we had to do a lot of the footwork for planning the project on our own which we were not prepared for in the beginning. I personally struggle with delegating work so using the ZenHub issues and separating tasks out for each person to take was helpful. Each team member had strengths so that they could better handle certain portions of the project so I didn’t have to worry so much about the parts I wasn’t as talented at.

Yasir Al_Jaroof: overall, It was a fun and exciting experience. I have learned various things from the experience and I have learned the importance of working hard in a team and completing tasks assigned in a team.

### Conclusions
If we were to do the project again, it likely would have been beneficial for us to try making a generic base while we waited for our sponsor, regardless if we had stayed in contact or not. We were delayed on progress for much of the project and at times suffered from a lack of direction because the project was not something we had come up with ourselves.

Given the struggles we had, we still accomplished many of our goals. The general concept behind the original intended project is there and is adaptable enough that it could perhaps serve its original purpose. Regardless, it is a base for a useful website to more than just Grand Valley.
Knowledge of databases was key in this project since most of the heavy lifting behind the decision tree is done by the database itself. Some previous knowledge of HTML and general web development would have been extremely helpful in the early stages of the project and later when redesigning the website’s appearance.
