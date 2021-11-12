                             
***
Restaurant Reviews According to Geographical Location
 
### 1.Abstract
Most of us have thought about where to go while eating, but we may not be able to decide exactly what we want to choose. Especially if we are going to eat from a place we have not been to before and we have no idea whether this place is good or bad, it can become an inextricable task. We decided to make an application in order to prevent this situation. Today, people spend an average of 248 minutes a day looking at their mobile devices and they aim to reach the information they want to learn quickly and easily ,After knowing this information we decided to make a mobile application. This project sorts the restaurants around the users according to their scores and distance from the user, and shows other comments made to the chosen restaurant by the other users. At the same time, it uses a captcha-style for Sign in to prevent bots from commenting.

### 2.Introduction
Thanks to this project, users will be able to learn how the restaurant food is, whether they comply with the hygiene rules, without going to certain restaurants, they will be able to post pictures to support what they say, and they will be able to decide whether the comments made by others are useful or useless. The number of active internet users has increased by 1036% in the last 20 years(413 million). to 4.66 billion)[2000 2021] and according to the documents published by Science, false stories and documents are shared faster than the truth [2.1] Since we estimate how much a user who uses a commenting site or application can trust this information in an environment where misinformation spreads so quickly and comfortably, we will first ask a commenter to share his/her comment with a picture that supports his/her comment. Since we think that it will not be completely reliable, we will authorize users to evaluate other users' comments (as useful and useless). Comments with a certain amount of useless evaluations higher than useful will be automatically deleted by the system. Likewise, there may be business owners who want to increase their restaurant's score, so they can log in to comment. required and d to login e a small captcha approval is required. While thinking about this project, we will add an option to show restaurants on the map, considering that there may be people who have just come to the city (There will be a certain score with the distance to the user and the points given by other users. Restaurants will appear on the map in different colors according to this score (from green to red). )so that the user will be able to read the reviews of the restaurant that is more attractive to him and choose whether he wants to go there.) Likewise, if the user knows what he wants to eat but does not know which restaurant he wants to go to, we can filter certain types of restaurants by searching with certain keywords. We will chart a path. 
### 3.Related Works

The development of technology in the field of information and communication, especially the Internet, facilitates consumers' access to kitchen information, and plays an important role in enabling kitchen entrepreneurs to market their products and develop a wider market. The development of technology brings along the need for mobility, especially the high use of smart phones. The rapid increase in smartphone usage has led to two billion active smartphone users worldwide in 2016, with Indonesia one of the countries with the third largest growth in smartphones, according to the Emarketer report. Indonesia is also expected to be the fourth largest smartphone user, with nearly 100 million active smartphone users in 2018. Culinary developments in Indonesia are accompanied by advances in mobile device technology and increased the mobility of consumer activities, thus eliminating the need for locations and restaurants. information emerges quickly and easily. This study aims to develop applications that can help consumers find information on mobile devices using Location Based Service (LBS) technology. Current technology also makes it easy for programmers to make this application, one of which is Location Based Service (LBS). Location-Based Service (LBS), is a service accessible via mobile devices that displays information connected to a network and can indicate the geographic location of the device or the location of a place like to find the nearest restaurant. Location Based Service (LBS) will facilitate users to search for remote areas and also what information is available at user-acquired location (Layona & Yulianto, 2016) [1].

Online food ordering has been adopted by most of the restaurants that offer food delivery. Customers using online food ordering showed gratitude to the technology and stated that online ordering met expectations. The advantages of ordering online are improved order certainty, high throughput, and improved customer relationship management. These will likely eliminate costs and operational threats for most restaurants. The survey found that when a consumer decides to purchase food online, it is influenced by multiple factors. The main key factors identified are time savings and convenience. People compare prices on the online meal delivery website and apps, and then review all product feedback and ratings before making their final choice of dish. Therefore, restaurants should make appropriate strategies to increase consumer confidence by receiving feedback, to encourage customers to share reviews about their food, and also to raise awareness of their online food market presence by displaying food products online (Girish Deore1 & Pranav Shete, 2016) [2]. 

Online food delivery services in urban areas rely heavily on urban transport due to the rather heavy traffic in cities. These services use user-generated content to encourage collaborative consumption among their members. The researcher evaluated the impact of traffic conditions (using the Google Maps API), key performance indicators of online food ordering and delivery services. From the overall research, it was found that although early deliveries showed a quality issue association with the number of comments made by customers after receiving orders at the door, traffic conditions had no practical effect on throughput and delivery time fulfillment (Juan C. Correa, 2017) [3].

Mobile apps are the easiest way to order food. It has been observed that there is an exponential growth in online food ordering due to the rapid increase in mobile users. Consumers find it very easy to search websites or apps to select dishes from restaurants they like. Reviews and ratings given by consumers on websites are helpful in making purchasing decisions for new customers. Filters are also added to websites and mobile apps to categorize and customize the order according to the consumer's need. Everyone is a stakeholder in business. However, the most important stakeholder is the customer. Delivery time is the most important and decisive factor in customer retention. Company employees also know that delaying an order means consumers are more likely to switch to other food ordering and delivery services. Food delivery companies understand the importance of delivery time very well, so they provide live tracking order facility to know the arrival time of their orders. Order tracking is completely dependent on GPS (global positioning system), meaning delivery agent needs to enable GPS service on mobile or vehicle so that customer and consumer can track the cargo on mobile phone. Relationship is the key to success in the service industry, so companies focus more on building strong relationships with customers. In food delivery services, the company does not take ownership of the food flavor. This responsibility is taken by the restaurant owners. The main concern of the meal delivery service is to provide the food to the door of the consumer and this within the promised time frame (William R. King, Jun He, 2006) [4].

If online food ordering services offer a delivery option, the customer will be more satisfied and a confirmation email will be sent to the customer regarding the order status. In the current scenario, every online food ordering and delivery service company has a mobile app in various app stores, and almost many people carry smartphones in urban areas. When an order is placed through the mobile application, the customer can track their orders via the mobile application, thanks to the GPS installed on each smartphone. The app also shows the estimated time of delivery (Shantashree Das, Debomalya Ghose) [5].

# 4.Background
## 4.1 Location-Based Services (LBS)
Location-Based Services (LBS) is a general term used to describe the technology used to locate the device in use. LBS is a service that is used to find out the position of the user, then uses that information to provide personalized services and applications. The two main elements of LBS are:
## 4.2 Location Manager (API Maps)
Providing tools/sources for LBS, Application Programming Interface (API) Maps provides facilities for displaying, manipulating maps along with other features such as satellite views, roads, or a combination thereof. This package is located at com.google.android.maps.
## 4.3 Location Providers (API Locations)
Users can determine their location, track movement/movement, as well as proximity to a specific location by detecting displacement.
Currently, it is built from new information and communication technologies (New Information and Communication Technologies / NICTS) which include: mobile telecommunications systems and handheld devices, with data originating from the internet and Geographic Information Systems (GIS) using spatial databases. 
Location-Based Services have five important components, which include:

* Mobile Devices: A tool used by the user to request the required information. Information can be provided in the form of sound, images, and text.

* Communication Network: a communication network that sends user data and requested information from the mobile terminal to the Service Provider and then sends the requested information back to the user. Communication Network can be a cellular network (GSM, CDMA), Wireless Local Area Network (WLAN), or Wireless Wide Area Network (WWAN).

* Positioning Component: To process service, the user's position must be known.

* Service and Application Provider: Service providers offer a wide range of services to users and are responsible for processing the information requested by users.

* Data and Content Provider: Service providers do not always keep all the required data accessible to the user. For that, data can be requested from data and content providers.
 
# 5. Conclusion
The results that can be obtained from the application of a geographic information system to use the location search of a restaurant in the province of Ankara with an Android-based local-based service method are:
 
* The closest restaurant using a smartphone as this media application. 

* This system can make it easier for users to find the nearest restaurant, so it is easier for users to determine which restaurant to visit.

* The generated Google Maps road data is more complete to support a more diverse route selection.

There are lot of Review systems and gps systems but there is not much applications that combines those two system to create a new one. In our system we hope to create an application that would help users to find new places to go when they are hungry help them locate hidden nice restaurants in hard to find places. Users don’t even need to go to that location to know if that place is good or bad as other reviewers would score that place already. User’s could also get achievements for scoring a restaurant that doesn’t have any reviews or scores. In conclusion we hope to create a Restaurant reviewing application that would help user to find new locations to eat food and enjoy.

# 6.  References
 
1. Layona Rita & Budi Yulianto, An Implementation of Location Based Service (LBS) for Community Tracking. Accessed on https://journal.binus.ac.id/index.php/comtech/article/view/3749/3129 .
 
2. Girish Deore1, Pranav Shete. To Study the Inclination of Consumers in Baner Area in Relation to the Online Food Ordering. Accessed on https://hmct.dypvp.edu.in/Documents/Girish-Paper.pdf .

3. Juan C. Correa, Phillip Broker, Gopal Sakarkar. Urban Mobility and Food Ordering Services: A Web Mining Perspective. Accessed on https://www.researchgate.net/publication/319493783_Urban_Mobility_and_Food_Ordering_Services_A_web_mining_perspective .
 
4. William R. King, Jun He. A meta-analysis of the technology acceptance model. Accessed on https://www.researchgate.net/publication/222297603_A_meta-analysis_of_the_Technology_Acceptance_Model#read .

5. Shantashree Das, Debomalya Ghose. Influence Of Online Food Delivery Apps On The Operations Of The Restaurant Business. Accessed on http://www.ijstr.org/final-print/dec2019/Influence-Of-Online-Food-Delivery-Apps-On-The-Operations-Of-The-Restaurant-Business-.pdf
2000. https://ourworldindata.org/internet#:~:text=Globally%20the%20number%20of%20internet,online%20for%20the%20first%20time.
2021. https://www.oberlo.com/blog/internet-statistics
2.1 https://www.science.org/doi/ 10.1126/science.aap9559
***
