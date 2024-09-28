
# 🛍️ **E_OnlineShop.WebSite Documentation**

## 🌐 **Overview**
Welcome to the **Online Shopping Application** repository! This project is a comprehensive example of an e-commerce application designed using the **Layered Architecture** and **MVC (Model-View-Controller) pattern**. The application demonstrates best practices for designing **scalable**, **maintainable**, and **efficient** web applications.

### ✨ **Features**
- 🛒 **Product Catalog:** View and search products available in the online store.
- 👤 **User Management:** Register, login, and manage user profiles.
- 🛍️ **Shopping Cart:** Add, update, and remove items from the shopping cart.
- 💳 **Checkout:** Complete purchases and process payments.
- 📦 **Order History:** View past orders and track current orders.
- 🔧 **Admin Panel:** Manage products, categories, orders, users, and roles.
- 🔑 **External Login:** Use Facebook and Microsoft for user authentication.
- ☁️ **Deployment:** Deploy the application to Azure cloud.
- 🗄️ **Database:** Use SQL Server for data management.

---

## 📈 **Agile Methodology Documentation**

### 📅 **1. Planning**
#### 📋 **1.1 User Stories**
- **As a customer,** I want to 🔍 **view and search products** so that I can find what I need.
- **As a customer,** I want to 🛒 **add items to my shopping cart** so that I can purchase them.
- **As a customer,** I want to 📝 **update my personal information** so that my account is always accurate.
- **As a customer,** I want to ❌ **delete my account and download my information** so that I can control my data.
- **As a customer,** I want to 📧 **receive an email verification** when I log in to secure my account.
- **As a customer,** I want to ✅ **receive an email confirmation** when I successfully place an order.
- **As an admin,** I want to 🛠️ **manage products and orders** so that I can maintain the store.
- **As an admin,** I want to 👥 **manage users, grant/revoke roles, and manage accounts** to control access and permissions.
- **As an admin,** I want to 📦 **check and manage orders, cancel pending orders, process approved orders, and ship orders** to ensure timely delivery.

#### 🗓️ **1.2 Sprint Planning**
- **Sprint 1:** 🛠️ Set up the project structure and basic navigation.
- **Sprint 2:** 📚 Implement product catalog and user management.
- **Sprint 3:** 🛒 Develop shopping cart and checkout functionality.
- **Sprint 4:** 🔧 Create an admin panel for managing products, orders, users, and roles.
- **Sprint 5:** 🔑 Implement user account management features (update info, delete account, download info).
- **Sprint 6:** 📧 Add email verification and order confirmation functionalities.
- **Sprint 7:** 🔗 Integrate external login (Facebook and Microsoft) and deploy to Azure cloud.
- **Sprint 8:** 🧪 Finalize the application and perform testing.

![Project organization chart (Community)](https://github.com/user-attachments/assets/5e6ea8f0-5fd0-4fb6-99f6-309e9f077db8)


---

### 📝 **2. Requirements**
#### 🎯 **2.1 Functional Requirements**
- 👤 **User registration and login** (including external login with Facebook and Microsoft).
- 🔍 **Product search and view**.
- 🛒 **Shopping cart management**.
- 📦 **Order processing**.
- 🔧 **Admin panel** for product, order, user, and role management.
- 👤 **User account management** (update info, delete account, download info).
- 📧 **Email verification and order confirmation**.
- ☁️ **Deployment on Azure cloud**.
- 🗄️ **SQL Server for data management**.

#### 🛡️ **2.2 Non-Functional Requirements**
- 🚀 **Scalability:** Handle a large number of users and products.
- 🔒 **Security:** Protect user data and transactions.
- ⚡ **Performance:** Ensure fast load times and response rates.

---

### 🏛️ **3. Design**
#### 🧩 **3.1 Architecture**
The application follows a **layered architecture**:
- 🎨 **Presentation Layer:** Handles the user interface and user interaction. This is where the views (HTML, CSS, JavaScript) reside, managed by the MVC controllers.
- 🧠 **Business Logic Layer:** Contains the core functionality and business rules. It processes user inputs, performs validations, and executes business logic.
- 💾 **Data Access Layer:** Manages interactions with the database. It provides methods to perform CRUD operations and handle data persistence.
- 🗄️ **Data Layer:** Represents the database schema and data models used by the Data Access Layer.

#### 🛠️ **3.2 MVC Pattern**
- **Model (M):** 📊 Represents the data structure and business logic. It is responsible for retrieving, storing, and processing data from the database.
- **View (V):** 🖥️ The user interface components. It displays data to the user and provides forms for user input.
- **Controller (C):** 🎮 Manages user input and interacts with the Model to update the View. It handles the flow of data between the Model and the View.

---

### 🔨 **4. Implementation**
#### 💻 **4.1 Development Environment**
- **Languages:** 🟦 C#, JavaScript, HTML, CSS.
- **Tools:** 🛠️ Visual Studio, Git, GitHub.

#### 📂 **4.2 Code Structure**
- **Controllers:** 🎮 Manages the flow of data.
- **Models:** 🗂️ Defines the data structure.
- **Views:** 🖥️ Renders the user interface.

---

### 💻 **Example: OrderController.cs**
```csharp
public class OrderController : Controller
{
    // Controller code here
}

```
📝 5. Testing  
🧪 5.1 Unit Testing  
Tools: xUnit, Moq  
Focus: Test individual components for correctness.  

🔗 5.2 Integration Testing  
Tools: Selenium, Postman  
Focus: Test interactions between components.  

🚀 6. Deployment  
🔄 6.1 Continuous Integration  
Tool: GitHub Actions  
Purpose: Automate build and test processes.  
Workflow File: .github/workflows/master_rg-shope-westeurope-dev-001.yml  

🌐 6.2 Continuous Deployment  
Platform: Azure Web Apps  
Steps:  
✅ Checkout code  
🛠️ Build and publish with .NET  
☁️ Deploy to Azure Web App  

🛠️ 7. Maintenance  
📊 7.1 Monitoring  
Use Azure Monitor to track application performance and errors.  

🔄 7.2 Updating  
Follow the Agile methodology for continuous improvement and updates.  

🧩 8. Diagrams  
📊 8.1 Architecture Diagram  

**= An overview of the application's architecture:**


![diagram-export-8-31-2024-5_52_30-AM](https://github.com/user-attachments/assets/536d2f9f-59a8-4057-a79d-2558e71c7ff8)

🔄 8.2 Use Case Diagram

**- Represents behavioral diagram the functional requirements of a system:  **


![digram](https://github.com/user-attachments/assets/86cb77b3-57b7-426b-b1d5-32a6fe730677)




🔄 8.2 Activity Diagram  

**- Demonstrates the workflows of the application's main processes:**



![activity2](https://github.com/user-attachments/assets/fd4d78e5-0a5c-49e7-a680-f8d762e0dfd3)

📦 8.3 Class Diagram  


**- Represents the structure of classes within the application:**


![Class dagram](https://github.com/user-attachments/assets/3375500b-65cd-42f2-b2a1-f074f30d0f0f) 

📦 8.4 The Sequence Diagram

**- diagram that shows how objects interact with each other in a particular sequence of events:**

![diagram-export-8-31-2024-5_30_40-AM](https://github.com/user-attachments/assets/942bcc7f-b398-4117-bd4d-c40ab4913860)


📝 Scenarios for User Stories  

🛒 Scenario 1: Customer views and searches products  
Given a customer is on the home page  
When they enter a search term in the search bar  
Then they should see a list of products matching the search term  

🛍️ Scenario 2: Customer adds items to their shopping cart  
Given a customer is viewing a product  
When they click "Add to Cart"  
Then the item should be added to their shopping cart  

👤 Scenario 3: Customer updates their personal information  
Given a customer is logged in  
When they navigate to their profile settings  
Then they should be able to update their personal information  

❌ Scenario 4: Customer deletes their account and downloads info  
Given a customer is logged in  
When they navigate to account settings  
Then they should be able to delete their account and download their information  

📧 Scenario 5: Customer receives email verification upon login  
Given a customer logs into their account  
When they enter their credentials  
Then they should receive an email verification  

📦 Scenario 6: Customer receives order confirmation email  
Given a customer places an order  
When the order is processed  
Then they should receive an email confirmation  

🔑 Scenario 7: Admin manages users and roles  
Given an admin is logged in  
When they navigate to the admin panel  
Then they should be able to grant and revoke roles for users  

📦 Scenario 8: Admin manages orders  
Given an admin is logged in  
When they navigate to the orders section  
Then they should be able to cancel pending orders, approve orders, and process them for shipping  

📋 Backlog  
- Set up project structure and navigation  
- Implement product catalog  
- User registration and login  
- Shopping cart functionality  
- Checkout and order processing  
- Admin panel for product management  
- User account management  
- Email verification  
- External login integration  
- Azure deployment  

🔗 Conclusion  
The E_OnlineShop.WebSite project serves as a comprehensive example of best practices in web development. By following a layered architecture and utilizing the MVC pattern, the application demonstrates how to build a scalable, maintainable, and efficient e-commerce platform.
