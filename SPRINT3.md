## Repositories

* Kotlin repository: [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* Swift repository: [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)


## 1. Eventual Connectivity Scenarios [Max 15 points] 


## 2. List of Features Implemented
This section lists and briefly describes all the features implemented for this sprint. To make it clearer which type of feature is being referred to, for each feature the type is explicitly mentioned.

* Context aware functionality: It is possible to delete text fields content by shanking the user physical device. This action can be do it when creating a new transaction.
* functionality that uses at least one sensor: When creating a new transaction, whether it is an expense or an income transaction, it is possible to upload a photo with the receipt or bank statement so that it can be consulted later by the user in the transactions view.
* Functionality for users authentication: The implementation of this function was done in different ways for each platform. First, for both platforms we will use the account management function provided by firebase through its API. 
* Functionality that uses external services: To storage user´s data and photos of transactions Firebase Database and Firebase Storage will be used, respectively.
* Functionality that answers type 2 questions: When a transaction is created, if the balance is negative, the user is notified. Each time this event is identified, a unit is added to the variable to store the number of times the user has a negative balance.
* Smart Feature: Base on transactions history of the last month a linear regression model was built to predict next month incomes and expenses.
* Storage Images Locally: It is possible to save transactions photos on files in any of the platforms. In this way, it is possible to access these no matter how good is internet connection.
* Cache backup: When internet connection is nos stable, it is possible to still accessing the most relevant data by using data cache version.
* Synchronize data: When internet connection is restored, to warranty that data is consistent in both sources, the last updates that were made by the user are uploaded to firebase database.


## 3. BQ for Sprint 3


## 4. Eventual Connectivity Strategies


## 5. Local Storage Characteristics


## 6. Multi-threading Strategies


## 7. Caching Strategies


## 8. Ethics video
Link: 