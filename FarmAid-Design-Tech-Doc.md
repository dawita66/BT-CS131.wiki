**Motivation** 

Food security is a major concern in large swathes of the developing world. These regions often suffer from droughts and are often the most susceptible to the impacts of climate change. Bad farming practices due to a lack of education and resources lead to the mismanagement of soil resources further exacerbating the issue. Farmers will often plant the same crops repeatedly over many years and consequently deplete the mineral content in the soil. Extensive research has shown crop rotation to be extremely beneficial in restoring the mineral content in the soil and increasing the crop yield. 
 
**Idea** 

FarmAid is an SMS-based service that aims to alleviate food security concerns by increasing agricultural efficiency in developing regions. The app will use Machine Learning methods on historical data to provide recommendations for optimal crops to plant provide and educational material towards the up-keep of crops and maintenance of soil resources. Farmers can text the app with their location, amount of land they own and the most recent crop they planted on the land to receive recommendations on what to plant for the upcoming season. Additionally, the app will provide an educational feature that farmers can use to read up on best agricultural practices for their region.

**Architecture** 
![](https://github.com/dawita66/BT-CS131/blob/master/FarmAid%20Design.jpg)


**High Level Design** 	


Front End
The front end will mainly be an SMS Interface. The purpose of the interface will be to collect inputs into the system. These inputs will be used for
A Crop Recommendation Feature - Farmers can use this feature to get feedback on what crops to plant. It will take the inputs  (Location, plot_size, Previously_planted_crops)and return a recommendation for what crop to plant, the expected yield for the plot of land and the current & projected market value.
Educational Feature - Initiated by texting “Help” to the SMS end-point. This will trigger an interactive experience where the Farmer can define what s/he would like to learn about.

APIs

Twilio API - For SMS texting features. We will set-up a dedicated phone number to serve as an endpoint for the service to initiate interactions.

Internal APIs - We will define an API interface to communicate between the client and server-side applications
Back End Services	

Machine Learning Service - We will create a service to create an ML model and pipe the data into the databases. The ML model will take publicly available agricultural data as input and creates predictive results by crop type and region. This can be extended to support additional attributes like weather forecasts etc.
Relational Database to house the output of the ML model as well as storing the relevant educational content.
Outputs / What users can expect to see.
Crop Recommendation Feature - The application will return the recommended crop, the expected yield for the land size and the current & projected market value for the crop.
Informational Feature - The application will provide information on items like crop raising, erosion reduction, irrigation etc..
 
**Scope**

Core Features
The core feature will be the crop recommendation and educational features which will be accessible through SMS texting.  The user will send a text message with the required input and will receive a text response. Our internal API will facilitate the communication between our front-end and back-end services. For the ML model, we will make use of publicly available agricultural data to create our model. For our pilot/v1 implementation we will be using USDA data create and validate the model.
 
Stretch Goals/Nice-To-Have Features
Voice Support - Literacy rates among the expected user base is low. So if we enable voice support for one or both features, it will substantially improve the usability of the system.
Learning System - Taking user feedback to improve the system decision making is also a natural extension of the service.



**Appendix**
![](https://github.com/dawita66/BT-CS131/blob/master/unnamed%20(1).jpg)
![](https://github.com/dawita66/BT-CS131/blob/master/unnamed.jpg)

