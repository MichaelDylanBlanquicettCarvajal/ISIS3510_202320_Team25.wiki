_**We are a group of five members because one member, Cesar from Kotlin, withdrew from the course.**_

## Repositories

* Kotlin repository: [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* Swift repository: [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)


## 1. Eventual Connectivity Scenarios [Max 15 points] 
Before describing the eventual connectivity strategies and scenarios to be handled. It is essential to provide some context about how connectivity is handled in the application. Initially, as a data retrieval strategy, although there were some basic data that were stored in cache, the application was always connected, that is, the requests were always retrieved from an external server (Firebase) through the Internet.

For this sprint, we opted to change to an online first strategy in which if there is no internet, the data is retrieved from the local cache (Network falling back to cache). With respect to data fetching strategies, an expiration policy strategy will be employed to determine when to update the cached data. Specifically, it was established that, in case of not receiving a response to a request made to the backend in 0.5 seconds, the cache should be refreshed and temporarily desist from accessing firebase while the connection is established. Also, background fetch was implemented to update the cache data as soon as the application is executed.

In the following, the different eventual connectivity scenarios are presented along with a brief description, the strategies implemented for their management and a clear explanation of how the application in question behaves in them.

| Eventual Connectivity Scenario ID | 1 |
| ------------- | ------------- |
| Event Description  | The user is about to go to the virtual bank account of choice through the browser. |
| System Response  |  To avoid redirecting the user to external sites when there is no connection, the application detects that the internet connection is unstable and issues an alert to warn the user. |
| Possible anti-patterns  | Anti-pattern 6 & 10: Redirection without connectivity check. |
| Caching + Retrieving Strategy | Always Online. |
| Store type  | Local cache using user defaults. |
| Store Data Type | Key value <String, Boolean> |

| Eventual Connectivity Scenario ID | 2 |
| ------------- | ------------- |
| Event Description  | The user wants to add a new transaction (revenue or expense), but there is no internet connection. |
| System Response  | When making a request to the remote database the system does not receive a response after 0.5 seconds or directly receives an error, then the new transaction is added to the local cache. As soon as the connection is reestablished, the new transaction is uploaded to firebase. |
| Possible anti-patterns  | Blocked app and Unavailable Functionality after Connection Recovery. |
| Caching + Retrieving Strategy | Online First & Expiration Policy. |
| Store type  | Local cache using user defaults. |
| Store Data Type | Key value <String, String (JSON)> |

| Eventual Connectivity Scenario ID | 3 |
| ------------- | ------------- |
| Event Description  | The user wants either to consult his transactions or to delete one of these but the internet connection is not stable. |
| System Response  | When making a request to the remote database the system does not receive a response after 0.5 seconds or directly receives an error, then CRUD operations of transactions are carried out locally using local cache memory.|
| Possible anti-patterns  | Lost Content & Unexpected Result from Background process |
| Caching + Retrieving Strategy | Online First & Expiration Policy. |
| Store type  | Local cache using user defaults. |
| Store Data Type | Key value <String, String (JSON)> |

| Eventual Connectivity Scenario ID | 4 |
| ------------- | ------------- |
| Event Description  | User wants to store or view an image of a given transaction just when the internet connection is lost  |
| System Response  | If the system receives a firebase error or more than 0.5 seconds have elapsed without receiving a response, then the image is temporarily managed locally. |
| Possible anti-patterns  | Lost Content & Unexpected Result from Background process |
| Caching + Retrieving Strategy | Online First & Expiration Policy |
| Store type  | Local storage, App specific files. |
| Store Data Type | Key value <String, String (PNG)> |

| Eventual Connectivity Scenario ID | 5 |
| ------------- | ------------- |
| Event Description  | A user wants to check his tags and/or add or delete one when there is no internet connection |
| System Response  | When making a request to the remote database the system does not receive a response after 0.5 seconds or directly receives an error, then CRUD operations of tags are carried out locally using local cache memory. |
| Possible anti-patterns  | Lost Content & Unexpected Result from Background process |
| Caching + Retrieving Strategy | Online First & Expiration Policy. |
| Store type  | Local cache using user defaults |
| Store Data Type | Key value <String, String (JSON)> |

| Eventual Connectivity Scenario ID | 6 |
| ------------- | ------------- |
| Event Description  | A user queries his personal information within the application settings and the connection is lost. |
| System Response  | The system detects that there is no internet connection when it does not receive a complete response from the server, so it uses the cache copy of these instead. |
| Possible anti-patterns  | Lost Content |
| Caching + Retrieving Strategy | Online First, at launch time (background fetch), Expiration Policy. |
| Store type  | Local cache using user defaults |
| Store Data Type | Key value <String, String (JSON)> |

| Eventual Connectivity Scenario ID | 7 |
| ------------- | ------------- |
| Event Description  | The user is about to log out. Because the internet connection is unstable, the Firebase authentication API cannot be invoked. |
| System Response  | For security reasons, an alert appears indicating to the user that the request cannot be completed because there is no connection. By default, the session is automatically closed after a certain period of time. |
| Possible anti-patterns  | Unexpected Result from Background process & Unavailable Functionality after Connection Recovery |
| Caching + Retrieving Strategy | Always Online. |
| Store type  | Local cache using user defaults. |
| Store Data Type | Key value <String, Boolean> |

| Eventual Connectivity Scenario ID | 8 |
| ------------- | ------------- |
| Event Description  | A user wants to check his budgets and/or add or delete one when there is no internet connection  |
| System Response  | When making a request to the remote database the system does not receive a response after 0.5 seconds or directly receives an error, then CRUD operations of budgets are carried out locally using local cache memory. |
| Possible anti-patterns  | Lost Content & Unexpected Result from Background process |
| Caching + Retrieving Strategy | Online First & Expiration Policy. |
| Store type  | Local cache using user defaults |
| Store Data Type | Key value <String, String (JSON)> |

| Eventual Connectivity Scenario ID | 9 |
| ------------- | ------------- |
| Event Description  | The user wants to consult the graphs and some statistics of his transactions when he is not connected to the internet. |
| System Response  | As all data in this view is managed exclusively using local cache, whether or not there is an internet connection does not affect the system's operation in principle. |
| Possible anti-patterns  |  |
| Caching + Retrieving Strategy | At launch time & Always offline|
| Store type  | Local cache using user defaults |
| Store Data Type | Key value <String, String (JSON) |


## 2. List of Features Implemented
This section lists and briefly describes all the features implemented for this sprint. To make it clearer which type of feature is being referred to, for each feature the type is explicitly mentioned.

* Context aware functionality: It is possible to delete text fields content by shanking the user physical device. This action can be do it when creating a new transaction.
* functionality that uses at least one sensor: When creating a new transaction, whether it is an expense or an income transaction, it is possible to upload a photo with the receipt or bank statement so that it can be consulted later by the user in the transactions view.
* Functionality for users authentication: The implementation of this function was done in different ways for each platform. First, for both platforms we will use the account management function provided by firebase through its API. 
* Functionality that uses external services: To storage user's data and photos of transactions Firebase Database and Firebase Storage will be used, respectively.
* Functionality that answers type 2 questions: When a transaction is created, if the balance is negative, the user is notified. Each time this event is identified, a unit is added to the variable to store the number of times the user has a negative balance.
* Smart Feature: Base on transactions history of the last month a linear regression model was built to predict next month incomes and expenses.
* Storage Images Locally: It is possible to save transactions photos on files in any of the platforms. In this way, it is possible to access these no matter how good is internet connection.
* Cache backup: When internet connection is nos stable, it is possible to still accessing the most relevant data by using data cache version.
* Synchronize data: When internet connection is restored, to warranty that data is consistent in both sources, the last updates that were made by the user are uploaded to firebase database.


## 3. BQ for Sprint 3
The following are the business questions implemented for sprint 3:

* What percentage of expenses are accompanied by photos? (Type 3)

This question can help you understand the level of user engagement with the photo feature and whether it's worth investing in its improvement or promotion.

* How many users set budget limits? (Type 3)

This can help you assess the popularity of the budgeting feature and its effectiveness in helping users manage their finances.

* What are the most common income sources reported by users? (Type 4)

Understanding the primary sources of income for your users can inform potential partnerships or services that you could offer to them.

* How frequently do users opt for the "OTHER" category when recording their expense entries? (Type 2)

This can help identify whether users find the category selection process cumbersome and if there's room for improvement.

* What is the average balance in users' accounts at the end of each month? (Type 2)

This question can help to understand users' financial stability and trends in their account balances.

## 4. Eventual Connectivity and caching Strategies

#### Data Caching and Retrieving strategies
* **Online first and Network falling back to cache:** content is queried first from internet, and then from local cache if not available via internet (All views except summary view).
* **Always offline:** Summary view content is never requested from internet.

#### Data Fetching stategies
* **At launch time (background fetch):** the data is updated by using a background worker
* **Expiration policy:** every x secs/mins data is updated; the expiration time can be set up by the user


## 5. Local Storage Characteristics
* **Preferences:** Key-value structure for storing tuples that are persisted
* **App-Specific Files:** Files that are only accessible from the application and are deleted with the app
* **LocalStorage DB :** Utilizing Room in Kotlin to store data in a structured, efficient manner, ensuring that these files are only accessible from the application and are deleted when the app is uninstalled.

## 6. Multi-threading Strategies
### iOS (Swift)
* Unique API for handling multithreading in iOS apps
* Async execution (threads)
* Concurrent and Serial execution (threads)
* Predefined dispatch queues for execution of tasks based on QoS attributes
* Establishing dispatch groups wit timers to manage async tasks execution 

### Android (Kotlin)
* Coroutines that allows for suspending functions in main thread and background threads (Dispatchers.Main, Dispatchers.IO)
* Async Coroutines


## 7. Ethics video
Link: https://www.youtube.com/watch?v=ArQVINqnITM