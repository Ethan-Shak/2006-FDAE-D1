## Use Case: View Pre-School Details (UC-001)

**Last Updated By:** Ethan
**Date Last Updated:** 10/02/2025
**Created By:** Swedha
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor**          | <br>User<br>&emsp;                                                                                                                                                                                                       |
| **Description**    | <br>This use case describes how a user can access detailed information regarding a selected preschool.<br>&emsp;                                                                                                     |
| **Preconditions**  | <br>1. The system is operational and accessible via a web browser. <br> 2. The database contains relevant and up-to-date information.<br>&emsp;                                                                    |
| **Postconditions** | <br>The user successfully views the requested information.<br>&emsp;                                                                                                                                                    |
| **Priority**       | <br>High<br>&emsp;                                                                                                                                                                                                       |
| **Frequency of Use**| <br>Daily<br>&emsp;                                                                                                                                                                                                     |
| **Flow of Events** | <br>1. The user selects a preschool from the list of available preschools. <br> 2. The system displays the preschool's details, including reviews, pricing, and program information. <br> 3. The user scrolls through the information to view details about vacancies, contact details, and location. <br> 4. The system shows additional information about subsidy eligibility, key staff members, safety practices, meals, and childcare policies. <br> 5. The user can select an option to view the preschool's location on a map. <br> 6. The system displays the preschool's location.<br>&emsp;  |
| **Alternative Flows**| <br>1. The user directly searches using a search bar instead of browsing menus. <br> 2. The system filters and presents matching results.<br>&emsp;                                                                    |
| **Exceptions**     |<br>**Network Failure**: Fallback to cached preschool profiles. <br> 2. **Information Not Found**: Display an error stating "No preschool found." <br> 3. **Incorrect preschool name entered**<br>&emsp;           |
| **Includes**       |<br>1. Search functionality <br> 2. Filter functionality<br>&emsp;                                                                                                                                                      |
| **Special Requirements** |<br> 1. **Multi-browser support**: The system must be accessible on all major browsers. <br> 2. **Performance benchmark**: Data retrieval should not exceed 2 seconds. <br> 3. **Real-Time Data Updates**: Vacancy information must be refreshed daily at midnight. <br> 4. **API Dependencies**: Integration with OneMap API for geolocation verification, Google Maps embedding for directions and nearby amenities display. <br> 5. **Privacy Protocols**: Obfuscation of exact staff home addresses in contact details. <br> 6. **Maintenance**: Requires weekly API health checks every Sunday at midnight.<br>&emsp;  |
| **Assumptions**    |<br> 1. The user has basic web navigation skills. <br> 2. Data is regularly updated. <br> 3. The user is well-abled & does not possess any disabilities<br>&emsp;                                                     |
| **Notes and Issues**|<br> 1. Information provided to users must not be overwhelming and only key decision factors should be considered. <br> 2. In the event that users do possess disabilities such as hearing issues, additional functionalities have to be added such as speech-to-text functions.<br>&emsp; |

---
## Use Case: Receive Pre-School Recommendations  (UC-002)

**Last Updated By:** -NIL-
**Date Last Updated:** -NIL-
**Created By:** Mabel
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor** | <br>User <br>&emsp;|
| **Description** | <br>This use case describes how a user receives personalised recommendations for preschools based on the user's family requirements such as location, budget, and specific needs. The system will then be able to process the provided input and present a curated list of suitable pre-schools for the user. The user can view, save, or bookmark recommendations for future reference. <br>&emsp;|
| **Preconditions** |<br> 1. The user must have access to the application.<br>2. The system must have an up-to-date database of preschools and their relevant details.<br>3. The user must provide valid inputs, such as location, budget and needs, for personalised recommendations.<br>4. The input format is to be strictly followed when entering specific needs. <br>&emsp;|
| **Postconditions** |<br> 1. The user receives a list of recommended preschools matching the specific needs provided.<br>2. The user can save or bookmark preferred pre-schools.<br>3. The system may update its recommendation model based on user interactions. <br>&emsp;|
| **Priority** |<br> High <br>&emsp;|
| **Frequency of Use** |<br> Moderate; depends on the user's needs, and typically used when searching for pre-schools. <br>&emsp;|
| **Flow of Events** |<br> 1. The user selects the "Get Recommendations" option from the main menu.<br>2. The system prompts the user to enter their requirements including, preferred location, budget range, and specific needs such as bilingual programs, special education, curriculum preferences and more.<br>3. The user submits the required information.<br>4. The system processes the input and generates a curated list of recommended pre-schools.<br>5. The user views the recommended pre-schools and their details.<br>6. The user can save or bookmark preferred recommendations. <br>&emsp;|
| **Alternative Flows** |<br> User is unhappy with recommendations & decides to run another request with new requirements <br>&emsp;|
| **Exceptions** |<br> System did not manage to read the requirements accurately, resulting in poor recommendations provided <br>&emsp;|
| **Includes** |<br> AI recommendation algorithm <br>&emsp;|
| **Special Requirements** |<br> 1. Data Accuracy<br> &emsp;a. Requires daily updates to preschool databases (vacancies, pricing, programs)<br>2. Real-Time Processing<br> &emsp;a. Must generate recommendations within 2 seconds of submission<br>3. Scalability<br> &emsp;a. System must support 10,000 concurrent recommendation requests<br>4. Filter System<br> &emsp;a. Requires multi-criteria filtering for:<br> &emsp;&emsp;i. Location radius (1km-5km)<br> &emsp;&emsp;ii. Budget ranges (S$500-S$2000/month tiers)<br> &emsp;&emsp;iii. Special needs accommodations <br>&emsp;|
| **Assumptions** |<br> 1. User Capabilities<br> &emsp;a. Parents possess basic digital literacy to operate filter controls<br>2. Data Freshness<br> &emsp;a. Preschool information is updated before daily recommendation cycles<br>3. Geolocation Accuracy<br> &emsp;a. User location detection works within 100m precision for relevant suggestions<br>4. Special requests are properly formatted as requested. <br>&emsp;|
| **Notes and Issues** |<br> 1. With regards to special request formatting, it need not be exactly mentioned, however, it should at least be able to be easily deciphered by the AI algorithm solely based on raw data or some minor filtering backend code<br>2. A documentation has to be created for the AI algorithm to learn on how they should be providing recommendations<br> &emsp;a. E.g. Prioritizing proximity vs budget<br>3. Potential biases<br> &emsp;a. This is because AI algorithm will only operate based on historical data / published data that can be retrieved from the internet <br>&emsp;|

---
## Use Case: View Support Services Location (UC-003)

**Last Updated By:** -NIL-
**Date Last Updated:** -NIL-
**Created By:** Cherilynn
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor** |<br> User <br>&emsp;|
| **Description** |<br> This use case describes how a user uses the app to view the location of relevant social services agencies on a map. Upon doing so, they are able to obtain details about the respective agencies, including directions. <br>&emsp;|
| **Preconditions** |<br> 1. The user has installed the app and is logged in.<br> 2. The user is able to access the option "Social Services" on the main menu.<br>3. The system must have access to an integrated map service, ensuring that it is functional within the app. <br>&emsp;|
| **Postconditions** |<br> 1. The user has viewed the locations of relevant social services agencies on the map.<br> 2. The user may have viewed the details of a specific agency, including name, address, contact information, services offered and hours of office operation.<br>3. The user may have obtained directions to a specific agency. <br>&emsp;|
| **Priority** |<br> High <br>&emsp;|
| **Frequency of Use** |<br> Varies depending on family background <br>&emsp;|
| **Flow of Events** |<br> 1. The user selects the "Support Services" option from the main menu.<br>2. The system displays a map with marked locations of social services agencies.<br>3. The user selects a specific agency from the map.<br>4. The system displays the agency's details, including name, address, contact information, services offered and hours of office operation.<br>5. The user can choose to view directions to the agency.<br>6. The system provides directions using the integrated map service. <br>&emsp;|
| **Alternative Flows** |<br> If the user is unable to locate a specific agency on the app, they can use the search function to locate it.<br>The map then centres on the selected agency. <br>&emsp;|
| **Exceptions** |<br>1. If no relevant social services are found within the displayed area, the system will display a message which suggests the user to use the "Search" function or expand the search area.<br> 2. If details for a selected agency are not available, the system will display a message that says "Details are not available".<br>&emsp; |
| **Includes** |<br> Search functionality <br>&emsp;|
| **Special Requirements** |<br> 1. Performance requirements:<br> &emsp;a. The map should load within an appropriate time frame of 2 s and agency details should be displayed promptly once the user selects an agency. [Implied by Function 9.1.1]<br>2. Data Integrity:<br> &emsp;a. The data of social services agencies should be accurate and up-to-date.<br>3. Technical Dependencies<br> &emsp;a. Requires OneMap integration for directions [Function 6.1.1]<br>4. Maintenance<br> &emsp;a. Requires weekly API health checks every Sunday at midnight [Function 10.1.1] <br>&emsp;|
| **Assumptions** |<br> 1. The user has basic knowledge of map applications.<br>2. The app has access to a stable network connection.<br>3. Geolocation Accuracy<br> &emsp;a. User location detection works within 100 m precision for relevant suggestions <br>&emsp;|
| **Notes and Issues** |<br> Ensure that information is displayed in a clear and well-organised structure. <br>&emsp;|

---
## Use Case: View Financial Support Schemes (UC-004)

**Last Updated By:** -NIL-
**Date Last Updated:** -NIL-
**Created By:** Swedha
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor** |<br> User <br>&emsp;|
| **Description** |<br> This use case describes how a user views information about financial support schemes on the website <br>&emsp;|
| **Preconditions** |<br> 1. The user has accessed the website<br>2. The website is functioning correctly and has the necessary information loaded<br>3. The user has navigated to the main menu <br>&emsp;|
| **Postconditions** |<br> 1. The user has successfully viewed the details of a financial support scheme<br>2. The user may have saved or bookmarked the information for future reference <br>&emsp;|
| **Priority** |<br> High <br>&emsp;|
| **Frequency of Use** |<br> High <br>&emsp;|
| **Flow of Events** |<br> 1. The user selects the "Financial Support" option from the main menu<br>2. The system displays a list of available financial support schemes<br>3. The user selects a specific support scheme from the list<br>4. The system displays the scheme's details, including eligibility criteria and application process<br>5. The user can view additional information, such as contact details for assistance <br>&emsp;|
| **Alternative Flows** |<br> 1. If the user does not find the desired scheme in the list, they can use the search function to locate it<br>2. The system provides filtered results based on the query <br>&emsp;|
| **Exceptions** |<br> 1. The system fails to load the list of financial support schemes<br> &emsp;- The system displays an error message and prompts the user to try again later<br>2. The selected scheme's details are unavailable<br> &emsp;- The system notifies the user that the information is currently unavailable and suggests contacting support for assistance <br>&emsp;|
| **Includes** |<br> 1. Search functionality<br>2. Bookmarking or saving functionality <br>&emsp;|
| **Special Requirements** |<br> 1. The system must ensure that all information is up-to-date and accurate<br>2. The system should provide a user-friendly interface for easy navigation<br>3. Compatibility with different browsers and devices <br>&emsp;|
| **Assumptions** |<br> 1. The user has a basic understanding of how to navigate the website<br>2. The website has a stable internet connection <br>&emsp;|
| **Notes and Issues** |<br> Ensure that the information is presented in a clear and concise manner <br>&emsp;|

---
## Use Case: Receive Dengue Alerts (UC-005)

**Last Updated By:** -NIL-
**Date Last Updated:** -NIL-
**Created By:** Mabel
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor** |<br> User <br>&emsp;|
| **Description** |<br> This use case describes how the user will be able to receive alerts about nearby dengue rates and clusters. The system will be able to monitor nearby dengue outbreaks and clusters in Singapore, and send notification to users who have opted to receive dengue alerts in their area. Users will then be able to view information about the alert, including current dengue rates, historical outbreak statistics and safety tips against dengue. <br>&emsp;|
| **Preconditions** |<br> 1. The user must have an active account in the system.<br>2. The user must have opted to receive dengue alerts from the settings menu.<br>3. The system must have access to dengue rates and cluster data. <br>&emsp;|
| **Postconditions** |<br> 1. The user is notified of any dengue outbreaks in their area.<br>2. The user has access to detailed dengue outbreak rates, historical outbreak statistics and safety tips.<br>3. The system logs the alert notification for reference. <br>&emsp;|
| **Priority** |<br> High <br>&emsp;|
| **Frequency of Use** |<br> Varies; depends on the dengue outbreak frequency and the user location. <br>&emsp;|
| **Flow of Events** |<br> 1. The user navigates to the settings menu and opts in to receive dengue alerts.<br>2. The system continuously monitors dengue rates and clusters in the user's area.<br>3. When a new dengue alert is available, the system sends a notification to the user.<br>4. The user can tap on the notification to view the alert.<br>5. The system displays detailed dengue outbreak information, including the current dengue rates in their area, historical outbreak statistics, and safety tips and preventive measures against dengue.<br>6. The user can choose to view more information or choose to close the alert. <br>&emsp;|
| **Alternative Flows** |<br> AF1: User has not opted in for dengue alerts<br>&emsp; - The user will not receive any notifications<br>AF2: User dismisses the notification without opening it<br>&emsp; - The alert will remain accessible in the app's notifications section for later review <br>&emsp;|
| **Exceptions** |<br> E1: No internet connection<br>&emsp; - The system will not be able to fetch any dengue outbreak data<br>&emsp; - The user will not receive any dengue alert until an internet connection is restored<br>E2: Location services disabled<br>&emsp; - The system cannot determine the user's area and will not be able to send location-based alerts <br>&emsp;|
| **Includes** |<br> 1. Notification system to send dengue alerts.<br>2. Data monitoring system for dengue outbreak information. <br>&emsp;|
| **Special Requirements** |<br> 1. The system should ensure that notifications are timely and relevant to the user's location.<br>2. The interface should be user-friendly and allow users to easily manage alert preferences. <br>&emsp;|
| **Assumptions** |<br> 1. The user has a compatible device that can receive timely notifications.<br>2. The system has accurate dengue outbreak data from reliable sources. <br>&emsp;|
| **Notes and Issues** |<br> 1. Ensure alerts are not overly frequent to prevent notification fatigue.<br>2. Explore integration with health authorities for real-time outbreak data. <br>&emsp;|

---
## Use Case: View Nearby Amenities (UC-006)

**Last Updated By:** -NIL-
**Date Last Updated:** -NIL-
**Created By:** Ethan
**Date Created:** 05/02/2025

| **Attribute**          | **Value**                                                                                                                                                                                                     |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actor** |<br> User <br>&emsp;|
| **Description** |<br> This use case describes the process for a user to view nearby amenities, facilities, and transport options. The outcome is the display of detailed information about selected amenities and directions to reach them. <br>&emsp;|
| **Preconditions** |<br> 1. User is logged into the system.<br>2. The system has access to the user's location.<br>3. The integrated map service is operational. <br>&emsp;|
| **Postconditions** |<br> 1. The system displays detailed information about the selected amenity.<br>2. The system provides directions to the selected amenity. <br>&emsp;|
| **Priority** |<br> Medium <br>&emsp;|
| **Frequency of Use** |<br> Estimated to be used 50 times per day. <br>&emsp;|
| **Flow of Events** |<br> 1. The user selects the "Nearby Amenities" option from the main menu.<br>2. The system displays a map with marked locations of nearby amenities.<br>3. The user selects a specific amenity from the map.<br>4. The system displays the amenity's details, including name, type, and address.<br>5. The user can choose to view directions to the amenity.<br>6. The system provides directions using the integrated map service. <br>&emsp;|
| **Alternative Flows** |<br> AF. 1 If the map service is unavailable, the system displays a notification and provides a list of nearby amenities without map integration. <br>&emsp;|
| **Exceptions** |<br> EX.1 If the user's location cannot be determined, the system prompts the user to enter their location manually. <br>&emsp;|
| **Includes** |<br> N/A <br>&emsp;|
| **Special Requirements** |<br> The system must ensure the privacy and security of the user's location data. <br>&emsp;|
| **Assumptions** |<br> 1. The user has enabled location services on their device.<br>2. The integrated map service is reliable and up-to-date. <br>&emsp;|
| **Notes and Issues** |<br> N/A <br>&emsp;|
