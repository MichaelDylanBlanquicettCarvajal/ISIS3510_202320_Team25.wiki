## 1. Value Proposition

Our app is designed to be a user-friendly expense tracker offering a simple and intuitive interface while still offering a powerful tool to record all your expenses in one place, create budgets, generate immersive reports, among others. Basically, is the right call if you want to gain control of your financial life to pursue what you are passionate about. The value we are proposing is to record all your expenses, create budgets, and generate immersive reports to save money and reduce the spends. We will be able to show you detailed graphs of your expenses and incomes, give you summary of all your movements, link the apps you use to manage your money to our app, and be able to reach lower prices at comparing your expenses in the time. Our app will possible implement some features that our competence do not actually have: Provide users with real-time insights into their spending as transactions occur, go beyond expense tracking by allowing users to link their investment accounts and track their investment portfolio's performance alongside their everyday expenses, and utilize AI to provide forecasts and recommendations for upcoming bills and expected income.

## 2. Important aspects of the UI/UX design

### Colour palette and its rationale

Primary Color: #12CD8A (Greenish-Blue) - This color can convey a sense of growth, positivity, and financial stability. It's often associated with success and balance, making it suitable for a finance-related app.

Accent Color: #EE446D (Reddish-Pink) - Red is often used to draw attention and can signify alerts or important actions within the app. However, its use should be minimal to avoid overwhelming the user.

Neutrals: White and Gray - White provides a clean and minimalist look, while gray complements other colors and enhances readability. These neutral colors ensure a balanced and harmonious visual experience.

### Fonts

Inter: Is a highly readable, versatile, and modern sans-serif font. It offers excellent legibility, making it suitable for both headings and body text. Its clean design aligns with the minimalist and user-friendly aesthetics.

### Choosen icons

Material: To maintain a cohesive design language, consider using icons that complement the Inter font. Look for icons that are simple, easily recognizable, and suitable for financial elements such as transactions, savings, or expenses.

### Navigational patterns

Tab Bar Navigation: A group tabs representing the features of the app. This tab bar provides quick and easy access to different sections of the app, making it user-friendly and intuitive.

Stack Navigation: Within each tab, the app is going to use a Stack Navigation. Stack Navigation allows users to move forward and backward through a series of screens within a specific feature or section. 

Advantages:

Clarity: Users can easily understand the structure of your app with the visible tabs.

Efficiency: Tab bars offer efficient navigation to frequently used sections.

Consistency: Stack navigation within each tab maintains a consistent user experience.

Hierarchical Navigation: Stack navigation is ideal for features that involve a hierarchy of screens, allowing users to drill down into specific content.

### Prototype implementation
Below, we show both the prototype of the interface already updated with the views corresponding to the login and registration, as well as the repositories where the prototypes are already with the implementation in code. 

* **Mock-up:** https://www.figma.com/proto/scbr9mfEfBK7amgwjfVHgV/Untitled?type=design&node-id=4-10&t=7IzRlXxdz9sKoQuT-0&scaling=scale-down&page-id=0%3A1&starting-point-node-id=1%3A4

* **Kotlin prototype version:** [Android-App](https://github.com/MichaelDylanBlanquicettCarvajal/AndesSaves-Kotlin-Grupo_25)

* **Swift prototype version:** [iOS-App](https://github.com/jeberdugo/AndesSaves-iOS-Grupo_25)

To facilitate the visualization of the implemented views, this wiki tab shows an image for each of the views accompanied by the person in charge.

##  2.1 Swift Prototype (iOS App)

#### Login (Juan Esteban Berdugo)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/53890264/129d7273-b1e9-4def-ad50-e26109632531" width="375">

#### Register(Juan Esteban Berdugo)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/53890264/9645e3b6-3b0e-4e25-a525-a5265bb61ce3" width="375">

#### Main Menu View (Juan Sebastian Sanchez Delgado)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/e9ae4ba6-50b8-4bfa-887f-2ef839929589" width="375">

#### History View (Juan Sebastian Sanchez Delgado)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/67aa1acc-49b2-49fe-acf7-7bb68cbcc997" width="375">

#### Tags View (Juan Sebastian Sanchez Delgado)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/39fcb85a-7ce0-4d39-b98a-36dda663dbc5=375x812" width="375">

#### Accounts View (Juan Sebastian Sanchez Delgado)
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/88890362/b66aba46-7876-4b9f-a41d-c3c01a8a36ab=375x812" width="375">

#### Add Transaction(Mateo Martinez)

<img width="378" alt="Screenshot 2023-09-22 at 10 01 39 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/05d13a9f-2380-46ad-bdb4-1a777e14f8e3">

<img width="377" alt="Screenshot 2023-09-22 at 10 01 46 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/c0d34e79-cf1f-4d9e-a650-86cb12e8282e">

#### Budget(Mateo Martinez)
<img width="373" alt="Screenshot 2023-09-22 at 10 01 58 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/a49dbe60-8249-44d1-8bbb-df143db2df3c">

<img width="379" alt="Screenshot 2023-09-22 at 10 02 15 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/ce3512a3-c03c-4597-9a4f-094601655578">

<img width="373" alt="Screenshot 2023-09-22 at 10 02 08 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/17f52c2c-75c6-4645-80c9-37c222e3ead1">

#### Settings(Mateo Martinez)

<img width="381" alt="Screenshot 2023-09-22 at 10 02 27 PM" src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69615160/6c5ec877-b312-499d-a16a-720fb8cafc5b">






##  2.2 Kotlin Prototype - Android App

### Main Menu - David Santiago Suarez
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69486549/d4672857-37ea-4744-acd4-fbaddf9cea53" alt="Descripción de la imagen" width="381">

### History - David Santiago Suarez
<img src="https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69486549/858f3646-830f-4588-bad1-3aa3cb80f873" alt="Descripción de la imagen" width="381">

### Summary - Michael Dylan Blanquicett
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/f1357f03-4396-4360-9675-961d0f997b2b)

### Settings - Michael Dylan Blanquicett
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/69687536/af6c870f-9540-40fb-9a50-8becb319b59d)

### Summary - Cesar Uriel Perez Mosco
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/76510221/0bb88638-ad2b-4a5d-a9a2-68a5e1537326)

### Summary - Cesar Uriel Perez Mosco
![image](https://github.com/MichaelDylanBlanquicettCarvajal/ISIS3510_202320_Team25/assets/76510221/a2ad8745-54ad-4f62-ba89-d94598c8f23e)

