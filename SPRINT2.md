## Repositories

* Kotlin repository: [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* Swift repository: [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)

* Backend repository [Backend](https://github.com/jeberdugo/AndeSaves_Backend)

## 1. Implemented Business Questions

Below is a list of the business questions to be implemented for sprint 2 along with their rationale. In each case, the person in charge of implementation is also indicated:

* How many days does the user have a negative balance? (Type 2)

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

As for the source of the data, since all the selected questions can be answered from internal company data, then it is not necessary to define how the data flow is with external sources. Finally, since different types of databases are used for each type of application, so
it is essential to devise an integration mechanism to use all the data for the corresponding analyses. The Analytics Pipeline is shown below:

![pipeline drawio](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/cd2a8a72-0223-436f-b783-fed82517992b)

- **Data source**: The data source is where the raw data is generated and stored. For this app, the data sources are MongoDB and Firebase, which are NoSQL databases that can store structured and unstructured data in JSON format. MongoDB is used to store the user’s income and expense transactions, while Firebase is used to store the user’s profile, preferences, and authentication data.

- **Ingest and integration laye**r: The ingestion and integration layer is where data is extracted from data sources and integrated into a common format. For this application, the ingestion and integration layer includes the backend made in Node.js and the Firebase REST API. Node.js is a JavaScript runtime environment that can handle asynchronous and concurrent requests from the app. The Firebase REST API is a web service that can access and manipulate data stored in Firebase. Additionally, it uses Hevo, which is a non-coding tool that is used to clean and transform the data so that it can be used later in Big Query.The backend uses these tools to query the data from MongoDB and Firebase, transform it into a common schema and send it to the next layer.

- **Storage layer:** The storage layer is where the data is stored after being ingested and integrated. For this application, the storage layer is Big Query, it is a cost-effective, serverless enterprise data warehouse that runs on different clouds and adapts data volume. It uses integrated AI, machine learning and BI capabilities to gain valuable insights at scale.

- **Processing/computing layer**: The processing/computing layer is where data is analyzed and processed to generate information and reports. For this application, the processing/computing layer will also be using Big Query along with some other services available in Google Cloud. The tools available will enable the use of advanced techniques of machine learning, advanced data analytics, business intelligence to generate descriptive, predictive and prescriptive analysis from the data. The processing/computation layer can use these tools to create dashboards, charts, tables, and alerts that show the user’s income and expense trends, patterns, categories, comparisons, predictions, and recommendations.

- **Presentation layer**: The presentation layer is where the data is visualized and displayed to the user. For this app, the presentation layer can use Tableau, which is a visualization and data discovery tool from SalesForce. Tableau can use various components and libraries to create interactive and responsive user interfaces that show the results of the analytics pipeline. The presentation layer can also allow the user to interact with the data, such as filtering, sorting, drilling down, exporting, sharing, etc.

The designed pipeline is a batch processing pipeline, which is suitable for our case, where we are seeking to process data in defined intervals. These intervals can be every night, every week, etc.
By using this stack, we are going to be able to make complex analysis of large datasets and make important deductions and predictions about our costumers which not require real-time processing of data, but rather periodic updates.

## 3. Architectural Design (AD) [Max 15 points] 
Regarding the architecture, we choose a Client-Server architecture with a Mobile Application on the client side and a Node.js server on the server side.

![Architecture drawio (1)](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/53890264/62637078-0839-4567-bd5b-8332916dd0f4)

### Client Side:
In this part of the design, we outline the key architectural choices and design patterns employed in the development of our mobile applications. The architecture is structured around the MVVM (Model-View-ViewModel) pattern, with the addition of a Repository, a Singleton and the use of the Observer design pattern (facilitated by LiveData in Android). The following diagrams and explanations provide a detailed overview of our architecture design:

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

### Server side:

**MVC (Model-View-Controller) Pattern:**
- The patter is ideal for our backend server due to its clear separation of concerns. This separation allows for independent modification of  data handling logic (Model), and control flow logic (Controller), simplifying maintenance and scalability. The Model ensures accurate management of sensitive financial data, while the View allows for flexible presentation of this data, in this case, the view is in the client side. Lastly, the Controller provides well-managed application flow and efficient processing of business logic and incoming requests. Thus, MVC provides a robust, maintainable structure that can adapt to your application’s evolving needs.

**Adapter:**
-  In the context of your client-server architecture,  integrating an external service or API that returns data in a format not compatible with the application is a challenge. Instead of modifying the existing codebase, we create an adapter that translates or ‘adapts’ the data from the external service into a format that the application can easily handle. This not only preserves the integrity of the original code but also provides a flexible approach to handle future integrations with other services. The Adapter pattern thus promotes code reusability, maintainability, and scalability.


## 4. List of implemented features (IF)
This section lists and briefly describes all the features implemented for this sprint. To make it clearer which type of feature is being referred to, for each feature the type is explicitly mentioned.
* **Context aware functionality:** Dark mode that is activated taking into account the time of the time zone of the device displaying the app.
* **Smart functionality:** From transaction history, using predictive machine learning techniques see will show a projection of future spending by category. 
* **functionality that uses at least one sensor:** When creating a new transaction, whether it is an expense or an income transaction, it is possible to upload a photo with the receipt or bank statement so that it can be consulted later by the user. 
* **Functionality for users authentication:** The implementation of this function was done in different ways for each platform. First, for android we will use the account management function provided by firebase through its API. For iOS, the authentication function uses an unstructured mongo database to store the credentials.
* **functionality that uses external services:** For the implementation of the predictive model, an external API is used from the backend to obtain the estimates made from an external service.
* **functionality that answers type 2 questions:** When a transaction is created, if the balance is negative, the user is notified. Each time this event is identified, a unit is added to the variable to store the number of times the user has a negative balance.

## 5. Ethics video
* Link: https://youtu.be/uuUYaHxOCOs

## 6. Contributions
#### Juan Sebastian Sanchez Delgado (Swift Team)
* Views implemented: Main Menu, History, History Details, Tags and Accounts.
* Create data pipeline.
* Functions implemented: Context aware function and sensor function.

### Michael Dylan Blanquicett Carvajal (Kotlin Team)
* Implemented the configuration and accounts views.

### David Suarez (Team Kotlin)
* Everything except what Michael did.