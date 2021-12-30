**## 2. Approach**

The heart of the whole system is the database. Currently the system is only considered for term project. For large restaurants, performance considerations should be taken into account in terms of Hardware/Software capacity, page load time etc. In addition, vulnerabilities should be evaluated for large-scale systems. In the future this may also be available as a Mobile app and integrated in App stores.

There is a module that provides functionality for the Administrator only. It will not be available to any other users. Using a graphical interface, it will allow an Administrator to manage the menu that is displayed to users. Also, Administrator can add & delete restaurants and update restaurant information.

There are two types of users who can use this application. One is User and the other is Anonymous User. User can be able to create his/her new profile with its real information. If a user wants to rate a restaurant, he/she must have to log in with his own authentication. User can create his/her ID and make dynamic ratings of any restaurant. 

A Google Maps map loaded with the Google Maps API. A list of restaurants on the right side of the page that are within the area displayed on the map. The Google Maps map will focus immediately on the user’s location. It shows restaurants on the map based on their GPS coordinates. Restaurants that are currently visible on the map will be displayed in list form. You will see the average reviews of each restaurant (ranging from 1 to 5 stars). When you click on a restaurant, the list of reviews will be shown. Also, it shows the Google Street View photo via the corresponding API! The map will be updated in real-time to show the relevant restaurants. Our visitors also want to share their opinions about restaurants! We will add a review part for an existing restaurant. For the moment, there are not many restaurants or reviews. Fortunately, Google Places offers an API to retrieve restaurants and reviews! We'll use the search API to find restaurants in a particular display area.

Briefly,

* Admin can view/upload/replace/delete User, Anonymous User and Restaurant information.
* Admin can view all the feedbacks published by the customers. 
* The User can log in to the system after submitting the registration information.
* The User can search for restaurants based entirely by rating and restaurant type.
* The User can can post descriptions about a particular food place.

For now, the language used to build this application is Java and on the client side, and the Oracle database on the back-end.


Class Diagram:

[Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Restaurant-Reviews-According-To-Geographical-Location/blob/main/WhatsApp%20Image%202021-12-28%20at%2022.02.05.jpeg?raw=true)

Sequence Diagrams:

### Admin:

[Admin](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Restaurant-Reviews-According-To-Geographical-Location/blob/main/Admin.jpeg)

### Anonymous:

[Anonymous](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2021-2022-Restaurant-Reviews-According-To-Geographical-Location/main/Anonymous.jpeg)

### Logged_User:

[Logged_User](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Restaurant-Reviews-According-To-Geographical-Location/blob/main/Logged.jpeg)


Flowcharts:
-Yarın akşama eklenecek.