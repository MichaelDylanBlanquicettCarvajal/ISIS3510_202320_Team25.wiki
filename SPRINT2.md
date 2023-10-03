## Repositories

* Kotlin repository: [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* Swift repository: [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)

## 1. Implemented Business Questions

Below is a list of the business questions to be implemented for sprint 2 along with their rationale. In each case, the person in charge of implementation is also indicated:

* How many days does the user have a negative balance?

This question will help us to decide if it’s necessary to implement a guide to help the user control his/her finances and accomplish his/her goals in the app and tell him/her how to avoid a negative balance

* How many times do the tags are used when the user writes an expense or income? (Type 3)

This question will help us to decide if the tags are enough attractive for the user to use or if we need to change something to help the user categorize their expenses.

* Among the various expense categories available, which ones are rarely used by users in an average week? (Type 3)

This question will provide insights into which expense categories users find less relevant. The data gathered can help in making informed decisions about potentially removing or modifying these categories to streamline the app's interface and improve user experience.
* How many group budgets does the user creates per month? (Type 3) 

This question helps us to decide if group goal is useless or not, so we can change the feature or remove it from the app

* We are in the financial business to help the user to control his/her expenses. What are the products that the users consume the most according to their expenses in a month? (Type 4)

This question will help us to understand the financial habits in order to offer the users different products according to their habitual expenses.

* How much income does the user receive per month? (Type 5)

This question helps us to understand what kind of client is the user, and depending on the account the user has linked to the app we can offer some bank opportunities according to the type of client(Type 4), and we can know how the user registers his/her expenses on the app (Type 2) according to the experience with the app.

## 2. Analytics Pipeline (AP) [Max 5 points] 
First of all, it is important to emphasize that the main objective of the data pipeline is to obtain the insights needed to answer business questions. This means that the visualizations and reports generated can be handled only internally within the development team, but also in some cases they can be shown to the app users. It is important to keep this fact in mind, because depending on who the information is presented to, the flow of information will vary.

As for the source of the data, since all the selected questions can be answered from internal company data, then it is not necessary to define how the data flow is with external sources. Finally, since different types of databases are used for each type of application, it was decided to develop a pipeline for each particular case. Each of them is shown below:

- Data source: 
- Ingestion and integration layer: 
- Storage layer: 
- Processing/computation layer: 
- Presentation layer: 


## 3. Architectural Design (AD) [Max 15 points] 
Regarding the architecture, because the development flow for each platform is not the same, the designed architectures differ in some aspects. For this reason, it was decided to describe each one of them separately in two different sections.

### 3.1 Architecture for iOS implementation

### 3.2 Architecture for Android implementation (MVVM, Repository, Singleton, and Observer Pattern)
![ArchitectureKotlin drawio](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69486549/f3a2ea2e-1d34-436a-9af3-2d51b7db2bf5)

In this architecture design, we outline the key architectural choices and design patterns employed in the development of our mobile application. The architecture is structured around the MVVM (Model-View-ViewModel) pattern, with the addition of a Repository, a Singleton and the use of the Observer design pattern (facilitated by LiveData in Android). The following diagrams and explanations provide a detailed overview of our architecture design:

**MVVM (Model-View-ViewModel) Pattern:**
The MVVM pattern separates our application into three primary components:
- View (Activities with their respective XML layouts): These represent the user interface (UI) components of our application.
- ViewModels: ViewModels are responsible for handling the presentation logic. They utilize LiveData to enable reactivity in our UI components.
- Model: The Model encompasses our data and business logic.

**Communication Flow:**
- View to ViewModel: User interactions in the View are communicated to the ViewModel using UI events.
- ViewModel to View: The Observer pattern, facilitated by LiveData, allows the ViewModel to push data updates to the View, ensuring real-time synchronization.

**User Singleton:**
- We have implemented a User Singleton, ensuring a single instance of the user who has logged in throughout the application. This singleton provides convenient access to user-specific information.

**Repository Design Pattern:**
- Repository: Our Repository serves as an intermediary layer between the ViewModel and external data sources, specifically Firebase, our external database. The Repository is responsible for managing data retrieval, storage, and modification.

**Firebase Integration:**
- Our Repository seamlessly connects to the Firebase database to interact with external data. This decouples the data layer from the rest of the application, ensuring flexibility and scalability in case of future data source changes.

## 4. List of implemented features (IF)
This section lists and briefly describes all the features implemented for this sprint. To make it clearer which type of feature is being referred to, for each feature the type is explicitly mentioned.
* **Context aware functionality:** Dark mode that is activated taking into account the time of the time zone of the device displaying the app.
* **Smart functionality:** From transaction history, using predictive machine learning techniques see will show a projection of future spending by category. 
* **functionality that uses at least one sensor:** When creating a new transaction, whether it is an expense or an income transaction, it is possible to upload a photo with the receipt or bank statement so that it can be consulted later by the user. 
* **Functionality for users authentication:** The implementation of this function was done in different ways for each platform. First, for android we will use the account management function provided by firebase through its API. For iOS, the authentication function uses an unstructured mongo database to store the credentials.
* **functionality that uses external services:** For the implementation of the predictive model, an external API is used from the backend to obtain the estimates made from an external service.
* **functionality that answers type 2 questions:** When a transaction is created, if the balance is negative, the user is notified. Each time this event is identified, a unit is added to the variable to store the number of times the user has a negative balance.

## 5. Ethics video
* Link: 

## 6. Contributions
#### Juan Sebastian Sanchez Delgado (Swift Team)
* Views implemented: Main Menu, History, History Details, Tags and Accounts.
* Create data pipeline.
* Functions implemented: Context aware function and sensor function.

### Michael Dylan Blanquicett Carvajal (Kotlin Team)
* Implemented the configuration and accounts views.

### David Suarez (Team Kotlin)
* Everything except what Michael did.

## 7. Implemented Features:
* Log in
* Dynamic balance according to outcomes and incomes
* Add income to the app
* Add Outcomes to the app
* See the history of money movement
* Use images that help description of money movement
* Dark Mode
