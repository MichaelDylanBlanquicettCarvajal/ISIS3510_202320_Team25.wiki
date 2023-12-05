_**We are a group of five members because one member, Cesar from Kotlin, withdrew from the course.**_

## Repositories

* Kotlin repository: [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* Swift repository: [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)

## 1. Value Proposition 

**Value Proposition:** _Our app is designed to be your ultimate financial companion, offering seamless expense tracking and comprehensive money management. With a user-friendly interface, our goal is to empower you to take control of your finances effortlessly. From intuitive transaction recording to predictive analytics, we provide a feature-rich experience that goes beyond traditional expense tracking. Whether you're aiming to save money, gain financial insights, or collaborate on group budgets, our app is your key to achieving your financial goals_.

#### Justification
The innovative features implemented in our app directly contribute to the unique value it brings. For instance, shake-to-delete ensures a swift and error-free transaction entry, enhancing the overall efficiency of financial tracking. The inclusion of multimedia transaction records with photo uploads adds a visual dimension, giving users a comprehensive view of their financial history. Our secure authentication through Firebase underlines our commitment to user trust and data security.

Moreover, our app's strategic alignment with business questions showcases a commitment to understanding and addressing user preferences. By leveraging insights into group budget adoption, user categorization behaviors, and more, our app actively evolves to meet user needs. This user-centric approach not only fulfills our value proposition but also positions our app as an indispensable tool, empowering users to confidently manage their finances, make informed decisions, and achieve their financial goals effortlessly.

## 2. Micro-optimization strategies
Before proceeding to design and implement the corresponding micro-optimizations, it is essential to evaluate the current performance of the application in terms of memory management, GPU rendering, threding, etc. For this purpose, the profiling tools seen in the course will be used. 

In order to ensure the uniformity and consistency of tests before and after applying the relevant microptimizations. A test routine is built in which the most relevant functionalities of the application are executed as well as those that could most compromise the application's performance. It is important to clarify that all the tests carried out were done on a real device, ensuring that the initial conditions were as similar as possible

#### Test Routine
1. Open the application
2. Register 
3. Log in with the newly created account 
4. Go to the tag section, create 5 new ones and then delete 2 of the recently created ones
5. Create 5 new transactions by attaching a transaction photo to each of them 
6. Go to the History View and view the newly created transaction, enter one of them to see all the transaction details. Finally go back and remove 2 of the newly created transactions
7. Go to the budget view and create 3 new ones
8. Consult the information contained in the Summary View, including the predictive analysis
9. Send 3 suggestions in Settings view 
10. Close login

The execution of all the tests performed in the application is carried out on the same device. The following are the technical specifications of this to a large extent:

#### iOS Device
* Device: Iphone 11
* Ram: 4 GB LPDDR4X RAM
* Storage: 128 GB
* Processor: A13 Bionic chip (6-core CPU with 2 performance and 4 efficiency cores, 4-core GPU, 8-core Neural Engine)
* OS: iOS 16.0

#### Android Device
* Device: Alcatel Pixi 2
* Ram: 2 GB LPDDR4X RAM
* Storage: 64 GB
* Processor: Dual-core 1.0 GHz
* OS: Android 14

### 2.1 Initial Performance Evaluation
To study the performance of the application, the test routine will be executed repeatedly with different tools such as the Time Profiler and Allocations to evaluate how the application performs in different environments. Below are some images with the results of these tests along with the interpretation and analysis of the results given.

#### Threading (Time Profiler) 

<img width="1000" alt="Captura de pantalla 2023-11-29 a la(s) 5 55 39 p m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/d057774a-408c-4c0c-aead-d2ec17f94bbd">

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/df4cc920-3c18-4a5c-b342-0bf6007e11d6)

For this first test we used the native Time profiler tool, which helps us to analyze the CPU usage for each thread of the application, according to an execution time scale. The image above shows the results obtained for the most important threads. 
According to the tool, the main thread has a load of 81.7% and is the one with the highest peak CPU usage, as well as some delays in specific cases that slightly hinder the user experience. It is common that the main thread is the one that supports more load to be in charge of managing the views, the percentage is quite high and it would be convenient to delegate more tasks to other threads, as well as to implement more asynchrony to avoid some bottlenecks that are presented.
Using the Android Studio profiler, we can identify that the application correctly utilizes multithreading and the suspension and resumption of threads with coroutines. Additionally, the CPU usage percentage does not exceed 30% for most of the application's functions, which can be seen as a positive aspect.

Finally, after studying the code and the answers thrown by the console, it was evidenced that there are also cases where these slowdowns were caused by bugs. For example, when trying to log in, there are several restrictions that cannot be met in the view, which causes a slight delay during this process. 

#### Memory Usage (Allocations)
<img width="1000" alt="Captura de pantalla 2023-11-30 a la(s) 11 22 56 a m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/ce369bb0-8110-4ce9-8261-8dcaac8f65f8">

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/c6b3703f-9662-4bc7-bb52-348e286dc8cb)


The Allocations instrument in Xcode is a powerful tool for analyzing app's memory usage. It helps to track memory allocations, deallocations, and overall memory footprint during the execution of the app. 

The image immediately above shows the results obtained from minute 2 to minute 3:30. The reason for focusing on this time frame over another is mainly due to the fact that during this period the most demanding actions in terms of memory are presented, which are the creation of transactions with their respective photos. It was decided to omit the login and registration, because these actions are done remotely with firebase, so the memory used is not so significant.

The maximum peaks that are presented are of 120MiB approximately, which in principle are not so high. It is important to keep in mind that there is no universal limit in the use of memory that tells us if our app performs well, as this depends on the type of app to be developed and the technical capabilities of the cell phones that you want to support the application. Taking into account that some tasks such as image loading or the application of the predictive model are relatively demanding, it can be intuited that the use in principle is adequate.

It is vital to study more in depth the causes of all memory use peaks, because it can indicate that there are memory leaks in those points. Another parameter that may indicate inadequate memory usage is the trend that follows its use from beginning to end.  After 30 seconds of starting the routine, the memory usage is at 18.20MiB, while at the end of the rutin at minute 4 it is 44.68MiB. This suggests that there is an accumulation of memory during runtime, which may be due simply to cache storage and other temporary objects, but also to memory leaks.

Using the Android Studio tool, we can observe peaks in the usage of main memory, with the most noticeable occurring when logging in and entering the main page. This indicates that all necessary data is being retrieved from the database and stored in main memory. Additionally, as different interfaces are accessed, they are loaded into main memory, and the information from them is cleared by the garbage collector upon exiting each interface. Over time, the accumulation of memory may increase as more interfaces are visited (due to the preservation of views); fortunately, this memory usage does not seem to exceed 120 MB in a single session.

As for the statistics section, this provides valuable information about memory allocation and deallocation events throughout the runtime of your application. The way to interpret the different columns of the table is as follows:
* **Category:** Type of heap allocation
* **Persistent:** Number of bytes allocated during the time range and still existing at the end of it.
* **Num Persisted:** Number of allocations created during the selected time range and still existing at the end of it.
* **Num Transient:** Number of allocations created and destroyed during the selected time range.
* **Total Bytes:** Total number of bytes ever existing in the selected time range.
* **Num Total:** Total number of allocations ever existing in the selected time range.

This information can be especially useful to have a better idea of how well the allocations system within the app works. If the number of memory in persistent is low compared to that of transient, it means that most processes are evacuated and therefore less likely to have memory leaks. In this case, the bytes that still exist account for approximately only 0.01745% of the total that was generated, so it can be said that the use of memory is appropriate within the limits.

#### GPU Rendering (Metal System Trace)
<img width="1000" alt="Captura de pantalla 2023-11-30 a la(s) 2 29 51 p m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/8b69871e-87bd-4599-a35f-e1177da5dd87">

Metal System Trace is an instrument provided by Apple's Xcode development environment to analyze and profile the graphics performance of Metal-based applications on iOS and macOS devices. The results obtained after recording the given test routine can be viewed in the image shown right above. In this case, the entire timeline is shown in the image, to make a general analysis of how appropriate graphical processing is in the application. Firstly, as regards the thermal state during the run, at no time is an overestimated increase in the temperature of the device identified, which is positive because this way neither the performance nor the battery life is compromised as a result of the heat emission.

On the other hand, when evaluating the graphics of GPU usage, it can be evidenced that its use is practically continuous, although there are some parts in which it is almost not used, which probably represent those moments in which the application remained the same visually for a short period of time. What is desirable in these cases, is that the duration of frames is not so long, that the use of GPU is not excessive in any case and that use is consistent. For the case study, most of these conditions are met, which is a good indication.

There are 2 time points for which GPU usage is considerably high, indicating that such actions may represent unique fault points that should be taken into account. Finally, the instrument graphics display provides information about how often frames are rendered and displayed on the screen. The best thing is that the use is consistent and the duration is short. There are a few pretty clear peaks in the graphic, so it's an aspect to improve.

#### GPU rendering (Developer Options)

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/09254063-1b6a-4f4a-91a3-4b5184ab89b7)

By utilizing the Android profiler, specifically through developer options to monitor the GPU in our application, we can gather more precise details regarding its performance.

In the initial analysis, when assessing GPU usage, we observe that components in views, such as news, transactions, and budgets, are rendered efficiently, limited to a maximum of two overlays. This optimized behavior contributes to smooth performance, avoiding unnecessary redundancies in drawing.

However, while exploring the main views and the home page, we identify an area for improvement. It is noticed that the main components in these views overlap four or more times, suggesting a potential critical optimization point. Reducing this overdrawing in these specific sections could lead to a substantial improvement in overall application efficiency.

Regarding GPU buffering, a positive aspect is highlighted. During the transition between interfaces and interaction with components, we observe swift response times. This efficient performance is attributed to the fact that the information needed to render interfaces is typically processed within a single frame. This finding indicates effective synchronization between the GPU and the application, enhancing the user experience by minimizing wait times during navigation and interaction.

### 2.2 Micro-optimizations Implementation

This section shows the code-level micro-optimizations applied to improve memory, CPU and GPU usage, as well as other performance-related attributes. Since by sprint 4, the number of lines is already considerable, we opted for only placing some specific examples for each type of micro-optimization applied, instead of including all the changes made.

For each type of micro-optimization applied, first the original code will be shown and then the changes made along with a brief explanation of why it represents an improvement over the previous version. Finally, after having made all the respective changes, the profiling tests will be performed again and it will be analyzed if there are improvements with the changes made.

#### iOS

##### Micro-optimization 1: Reduce APK and bundle size by removing unused resources

Although at first glance the fact of eliminating unnecessary code seems to be not so significant, it is actually a good way to reduce the installation and loading times of the application. In addition, the size of the bundle or APK contributes to optimize the performance of the application, mainly in android since this depends in part on how feasible it is to run an AOT execution process to apply a greater compilation of the code when downloading the APK of the app. Due to the large number of changes made in this area, it is practically impossible to include all of them, but the most important ones are briefly described below.

<img width="500" alt="Captura de pantalla 2023-12-04 a la(s) 12 44 05 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/9759d195-e465-4e20-86e0-fd62acaf2c6b">

* **Deleting old code:** Although most of the views were already done, the implementation of the backend involved significant changes in the original code of the views. As a temporary measure, during development some of the previous code was commented out as shown in the image above for the MainMenuView. As part of the micro-optimization process we removed all of this old code that was not currently being put to use.
* **Uninstall libraries and stop importing libraries:** We uninstalled and stopped importing those libraries that are currently not being used and will not be used in the future. As part of the bundle or APK, the dependencies used by the application are included, so removing them significantly reduces the size of the executable. For the SaveAndes app, we mainly uninstalled dependencies of Firebase services that were not being used.

<img width="600" alt="Captura de pantalla 2023-12-04 a la(s) 1 01 04 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/aa9a0f5e-72f4-4d86-834f-4100f48ecb0c">

* **Elimination unused variables and code variables:** After a thorough review of the application code, we identified some code blocks and variables that were not being referenced anywhere in the respective scripts. The image above shows an example of a variable that was initially set to handle concurrency in the GroupQueue, but is currently unused.

##### Micro-optimization 2: Avoid unnecessary conversion
 
<img width="600" alt="Captura de pantalla 2023-12-04 a la(s) 12 08 17 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/10cd7298-c9f2-4485-93b9-83ef198bd7e0">

As stated above, one of the possible points of failure where more memory and GPU is being consumed is when saving and displaying transaction images. After studying the code shown in the image above, our team realized that much of the processing was due to image conversion. Also this process requires more memory, by observing the size of the same original images with respect to the converted ones, in all the cases studied those images that underwent some kind of conversion occupied more local storage space.

<img width="600" alt="Captura de pantalla 2023-12-04 a la(s) 12 19 18 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/85adcb04-6b68-408e-9047-ea83fb3f66f4">

For the above reasons, we chose to avoid making any additional conversions to the images. With the new version of the code shown in the second image, the processing times and the final size of the stored images are reduced, which in turn implies better times in the upload and download of the images, as well as helps to preserve the quality of the images. Additionally, some improvements have been incorporated to the function in question such as: progress control of the photo upload action, better error handling with more informative messages, etc.

##### Micro-optimization 3: Use lazy initializations and weak references
<img width="400" alt="Captura de pantalla 2023-12-04 a la(s) 2 17 53 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/7fafe28e-9d43-46ef-aed1-b36f1c3a0f08">

One of the pre-existing problems that may potentially be affecting application performance is memory-intensive use on resources that are not being used or for some reason not being removed. To deal with this problem, lazy initializations were used in iOS, this way only memory is occupied when these resources are going to be used and circular dependencies for concurrent cases are avoided. The above image shows the original code with which the instance 'motionManager' is initialized, which is responsible for identifying and generating events when a movement of the device is detected using the accelerometer.

<img width="400" alt="Captura de pantalla 2023-12-04 a la(s) 2 41 25 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/a0965baf-1885-4419-98f5-38a52002671a">

The second image of this section shows the change made to initialize the variable with the keyword 'lazy'. Basically, the change consists of placing the word before the word 'var'. It was decided to initialized this variable with lazy because it takes up a considerable amount of resources but it is only needed when the user shakes the cell phone in a form to delete its content. Also, other variables, instances or classes that were initialized with lazy were those responsible for the handling of the camera and the notifications.

With regard to the development of android in Kotlin, the keywords 'by lazy' are used to initialize in a lazy way. The same changes mentioned above were applied to android. Finally, they were used in some cases where weak references were implemented, to avoid memory leaks when cycles occur in circular references or dependencies.

##### Micro-optimization 4: Avoid creating unnecessary objects
<img width="600" alt="Captura de pantalla 2023-12-04 a la(s) 4 28 35 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/848c2328-4d7c-4775-b6be-dcba13f5fc6d">

During the code revision phase, some cases were found where there was redundant code that the same actions were executed several times unnecessarily, either because these actions are within loops or because they are initialized and declared every time they are called to a certain function. The picture just above shows an example of this problem. Each time the 'formatDate()' function is invoked, the variable is reinitialized and declared unnecessarily.

<img width="400" alt="Captura de pantalla 2023-12-04 a la(s) 4 30 09 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/b6c20af6-efcf-45a0-9bf0-5749588ed7c8">

To prevent additional memory being consumed every time this function is called, you choose to initialize and declare this variable from the beginning as an attribute of the class, so that you only have to access this from the function. The second image shows the code that represents this change. Besides that for the date, also changed the deployment of the 'DispatchQueue' and firebase instances so that they only had to be declared once at the beginning of each class

#### Android

##### 1. Avoid creating unnecessary objects and Prefer primitive types over wrappers, i.e., int vs. Integer:

Avoiding unnecessary objects and preferring primitive types over wrappers is beneficial for performance and memory efficiency. Primitive types have less overhead, use less memory, and involve fewer operations, leading to better overall program efficiency, especially in resource-constrained environments.

##### 2. In Android, Avoiding the use of findViewById frequently and using binding instead:

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/29e1dcc9-a036-4d46-a3c1-a0e655b6d259)

**View Binding in Android offers:**
* **Type Safety:** It generates type-safe view references, providing compile-time checks and reducing runtime errors.
* **Null Safety:** Direct references eliminate NullPointerException risks associated with findViewById.
* **Improved Performance:** View Binding is generally more efficient than findViewById, especially in complex layouts.
* **Code Conciseness:** It reduces boilerplate code, allowing direct access to views through generated binding classes, resulting in cleaner code.

##### 3. Use linters and code analyzers to detect micro-optimization opportunities:

**Before:**
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/6dcdc16b-0ffb-4048-a9fc-946f75c8e5a8)
**After:**
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/6bb8d617-56d8-441b-9133-3db1be681f51)


##### 4. Some changes in the XML files to increase perform:

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/46349d5b-f720-49f1-bde3-3357b2f92eeb)
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/20dc2e18-b8a6-4032-a0a3-829ce2890f79)

##### 5. Remove unused resources (e.g., bitmaps, files, xmls, etc):

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/00fe4eca-f881-47a8-bdfa-9576a24fd994)

Removing unused resources in Android is essential for a smaller APK size, faster builds, optimized runtime performance, and simplified maintenance.

### 2.3 Final Results
The results obtained for the proposed test scenario for each test are shown below. The aim of this section is to analyze performance again and conclude whether the micro-optimizations applied were effective or not.

#### Threading (Time Profiler)
<img width="1000" alt="Captura de pantalla 2023-12-04 a la(s) 5 19 13 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/c6c2c5d2-0d7b-483e-9817-c1668c39f9bf">

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/931acee7-5144-4c10-b3d2-a58cd7a53641)

Following the recent optimizations, a reevaluation of the application's performance using the Threading (Time Profiling) tool revealed some noteworthy changes. Previously, the main thread exhibited a high CPU load of 81.7%, which has now shown a slight improvement, reducing to 76.3%. However, there's a notable increase in the Phthread usage from a previous 2.7% to 8.3%. This significant shift in Phthread utilization could indicate the impact of specific optimizations targeting thread allocations or task reallocations. While the reduction in the main thread's load suggests some enhancement in performance, the unexpected rise in Phthread usage requieres a closer inspection to what was the cause behind this change. It depends on the specific scenario and it is important a further analysis to determine if there is an overall improvement in the application's performance.

#### Memory Usage (Allocations)
<img width="1000" alt="Captura de pantalla 2023-12-04 a la(s) 5 31 17 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/e928e5f7-7409-4f23-b4c2-b7683bc8c27e">

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/46de7358-0603-411a-a176-14f5bea24782)

The comparison of the memory usage before and after the optimizations shows a slight reduction in the overall memory footprint. In the initial profiling, the memory usage varied from 18.20MiB to 44.68MiB, while after the optimizations, it ranged between 17.38KiB to 43.24MiB. This suggests a more consistent memory utilization across the application's runtime.

The category-specific memory allocations also experienced changes. For instance, there are reductions observed in various categories such as Malloc 16.00 KiB, VM: CoreAnimation, Malloc 80 Bytes, and others. These reductions imply that the optimizations, particularly the removal of unused resources, elimination of unnecessary conversions, and avoidance of unnecessary object creation, have had a positive impact on memory allocation.

The decrease in memory usage across different categories indicates an effective utilization of resources and a more streamlined memory management strategy. However, it's crucial to note that certain categories may still exhibit similar memory consumption or slightly increased allocation, suggesting areas where further optimizations could be explored.

Overall, the optimizations seem to have positively influenced memory usage by reducing unnecessary memory allocations and improving the overall efficiency of resource utilization. 

#### GPU Rendering (Metal System Trace)
<img width="1000" alt="Captura de pantalla 2023-12-04 a la(s) 5 40 12 p  m" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/7c0e7783-ec58-4875-a30e-9ee1c0254256">

![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/8b122fd4-05df-4c2d-af77-d176b9c3cf8d)

The GPU Rendering analysis shows consistency and some improvements after the applied optimizations. The fact that there's continuity in GPU usage throughout most of the runtime, with occasional dips, indicates a consistent load on the graphics processor. This consistency is generally good, suggesting a steady and expected demand for graphics processing, contributing to a smoother visual experience.

Although the GPU usage remains mostly consistent, there are significant peaks noted at two specific time points. These peaks could signify potential bottlenecks or areas in the application that might require further investigation or optimization. While these high peaks might indicate specific actions within the application that demand intense graphics processing, ensuring that they don't cause lags or affect user experience negatively is crucial.

Furthermore, concerning the display and rendering of frames, there appears to be an improvement as the display peaked only once. This suggests that the rendering and displaying of frames have become more efficient after the optimizations, resulting in better performance in terms of displaying visuals to the screen.

The implemented micro-optimizations, such as reducing unused resources, avoiding unnecessary conversions, using lazy initializations and weak references, and avoiding unnecessary object creations, seem to have positively impacted GPU usage. The elimination of unnecessary code and variables, along with more efficient resource handling, likely contributed to smoother GPU utilization.

## 3. Functionalities Implemented

### 3.1 List of all the Features
#### 3.1.1 Sprint 2 Features
* **Context aware functionality:** It is possible to delete text fields content by shanking the user physical device. This action can be do it when creating a new transaction.
* **functionality that uses at least one sensor:** When creating a new transaction, whether it is an expense or an income transaction, it is possible to upload a photo with the receipt or bank statement so that it can be consulted later by the user in the transactions view.
* **Functionality for users authentication:** The implementation of this function was done in different ways for each platform. First, for both platforms we will use the account management function provided by firebase through its API. 
* **Functionality that uses external services:** To storage user's data and photos of transactions Firebase Database and Firebase Storage will be used, respectively.
* **Functionality that answers type 2 questions:** When a transaction is created, if the balance is negative, the user is notified. Each time this event is identified, a unit is added to the variable to store the number of times the user has a negative balance.
* **Smart Feature:** Base on transactions history of the last month a linear regression model was built to predict next month incomes and expenses.


#### 3.1.2 Sprint 3 Features
* **Storage Images Locally:** It is possible to save transactions photos on files in any of the platforms. In this way, it is possible to access these no matter how good is internet connection.
* **Cache backup:** When internet connection is nos stable, it is possible to still accessing the most relevant data by using data cache version.
* **Synchronize data:** When internet connection is restored, to warranty that data is consistent in both sources, the last updates that were made by the user are uploaded to firebase database.


#### 3.1.3 Sprint 4 Features
* **Managing Group Budgets:** Send requests to add a person to the group budgets through email invitations. There should be 2 new views: one * to send requests and one to accept them. In case there is not an stable internet connection or a Firebase error is received the app would use cache instead and notify the user about the problem (Caching strategies).
* **Articles Function:** New view with news and articles about personal finance. If there is not internet connection the last articles saved using local storage will be displayed (Local Storage).
* **Suggestions System:** Send complaints or suggestions via configuration. As a measure to prevent bugs an internet related problems, concurrency will be use to manage errors and to change the content of the view instantly using the main thread (Concurrency).
* **In-app Advertisement:** Banner advertisement in the main menu (Concurrency).

### 3.2 Business Questions Implemented
#### 3.2.1 Sprint 2 BQ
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

#### 3.2.2 Sprint 3 BQ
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

#### 3.2.3 Sprint 4 BQ
* How much memory do we need to load the expenses from 1 month in the option “history” in a period without crashing the app? (Type 1)

This question helps us to know how we can improve the loading page when the user wants to see his/her history so it does not crash because of too many items.

* How many times does the user have updated his/her goals/budgets? (Type 2)

This question will help us to define if we are really helping the user to accomplish the goals they have made, and they are in continue learning or they may need some help to keep their motivation to have more objectives.

* How many suggestions and claims has the user sent? (Type 2)

Knowing the number of suggestions and claims sent by a user can be valuable for improving the overall user experience.


* In the actual market, which are the popular functionalities offered by our competition? (Type 3)

This question helps us define if we are making a change from the market about functionalities and what features we should add

*  What are the most used categories among users that set a individual goal /budget in a month? (Type 4)

This question helps to know how people want to spend their money and how can be some products offered to the users.


* Are there particular expense categories in which users consistently exceed their budget during specific months, even when comparing these trends to previous years? (Type 5)

This question falls under feature analysis (Type 3) and benefits from data (Type 4). By identifying patterns of overspending in specific categories over time, we can enhance the app's insights and recommendations. Additionally, this information holds potential value for third-party companies seeking consumer behavior trends for targeted marketing or product offerings, aligning with Type 4 objectives.
 
### 3.3 Eventual connectivity strategies
#### 3.3.1 Sprint 3 Strategies
##### Data Retrieving strategies
* **Online first and Network falling back to cache:** content is queried first from internet, and then from local cache if not available via internet (All views except summary view).
* **Always offline:** Summary view content is never requested from internet.

##### Data Fetching stategies
* **At launch time (background fetch):** the data is updated by using a background worker
* **Expiration policy:** every x secs/mins data is updated; the expiration time can be set up by the user


#### 3.3.2 Sprint 4 Strategies
##### Data Retrieving strategies
* **Online first and Network falling back to cache:** content is queried first from internet, and then from local cache if not available via internet (All views except summary view). All the new functions of this Sprint follow this strategy.

##### Data Fetching stategies
* **Pull (on user demand):** the data is retrieved from firebase by using using a particular command and path.
* **At launch time (background fetch):** the data is updated by using a background worker


### 3.4 local storage strategies
#### 3.4.1 Sprint 3 Strategies
* **Preferences:** Key-value structure for storing tuples that are persisted
* **App-Specific Files:** Files that are only accessible from the application and are deleted with the app
* **LocalStorage DB :** Utilizing Room in Kotlin to store data in a structured, efficient manner, ensuring that these files are only accessible from the application and are deleted when the app is uninstalled.

#### 3.4.2 Sprint 4 Strategies
* **Preferences:** Key-value structure for storing tuples that are persisted. It is used to keep a backup in case internet connection is lost in both app versions.
* **LocalStorage DB :** Utilizing Room in Kotlin to store data in a structured, efficient manner, ensuring that these files are only accessible from the application and are deleted when the app is uninstalled. It is utilized to storage user's personal data to avoid to retrieve this data over and over again from firebase, despite it almost never changed.

### 3.5 Multi-threading strategies
#### 3.5.1 Sprint 3 Strategies
##### iOS (Swift)
* Unique API for handling multithreading in iOS apps
* Async execution (threads)
* Concurrent and Serial execution (threads)
* Predefined dispatch queues for execution of tasks based on QoS attributes
* Establishing dispatch groups with timers to manage async tasks execution 

##### Android (Kotlin)
* Coroutines that allows for suspending functions in main thread and background threads (Dispatchers.Main, Dispatchers.IO)
* Async Coroutines

#### 3.5.2 Sprint 4 Strategies
##### iOS (Swift)
* All Swift concurrency and multithreading strategies were implemented using the Grand Central Dispatch (GCD), which is all-in-one API for handling multithreading in iOS apps.
* Async execution in the main thread to update the view content with recent changes. Specifically, this strategy was helpful to notify the user that a suggestion or a group budget were submitted correctly. 
* Concurrent and Serial execution (threads)
* Predefined dispatch queues for execution of tasks based on QoS attributes
* Establishing dispatch groups with timers to manage async tasks execution


##### Android (Kotlin)
* Coroutines that allows for suspending functions in main thread and background threads (Dispatchers.Main, Dispatchers.IO)
* Async Coroutines
* Suspend and Resume for managing long term tasks (Coroutines)


### 3.6 Caching strategies
#### 3.6.1 Sprint 3 Strategies
##### iOS (Swift)
* **NSCache<K,V>:** It holds strong references, and there are several auto-eviction policies, which remove elements when there is pressure for memory allocation from other apps.

##### Android (Kotlin)
* **Android.util.LruCache <K, V>:** Optimized cache (map) that evicts least-recently-used items. If not referenced anywhere, then the evicted objects are eligible for garbage collection.

#### 3.6.2 Sprint 4 Strategies
##### iOS (Swift)
* **NSCache<K,V>:** It holds strong references, and there are several auto-eviction policies, which remove elements when there is pressure for memory allocation from other apps.

##### Android (Kotlin)
* **Android.util.LruCache <K, V>:** Optimized cache (map) that evicts least-recently-used items. If not referenced anywhere, then the evicted objects are eligible for garbage collection.

## 4. Ethics Video
* **Link:** https://youtu.be/hLuNrU5Plak
