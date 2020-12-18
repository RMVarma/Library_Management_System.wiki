Welcome to the Library_Management_System wiki!

Team ID: 2 

Team Leader: Lalith Chandra Attaluri (Class ID: 3) 

Team Members: 

•	Madhu Varma Rudraraju (Class ID: 21) 

•	Udaya Byreddy (Class ID: 6)

Story of the Project:

Most of the public library applications which we observed are lack of different privileges between admin and user. Hence admin will be the only point of contact to issue the books and renew them. The only privilege user have is to browse the books that are available for checkout. During this pandemic time as most of the people are working from home we have taught of including self-checkout privilege for users and also self-renewal. Also we are offering different set of privileges for users and admin. Users will also able to track his past activity which is lacked in many public library applications.

Data:

Dataset which we are using is a manually built dataset that contains information of all the books that are available in UMKC library and the dataset targets the Undergraduate and Graduate students having a diversified backgrounds. The fields in the dataset represent the main characteristics in the story. As this is not sensitive information, there is no risk in disclosing the data
Our dataset contains 9 columns in which two of the columns will be updated during the runtime and 236 records. Please find the column names and their description below.

•	booktitle: Title of the book

•	author: Name of the book author

•	category: Categories to which the book is related to

•	desc: description of the book

•	stock: number of books that are available for check out

•	ISBN: ISBN value of the book which we considered as unique

•	issuedTo: User to which book had been issued to. This column is initially empty and is updated once the book is checked out by any user.

•	issuedDate: Date on which book is issued. This column is initially empty and is updated when the book is issued.

•	returnDate: Date on which book had to be returned. This column is initially empty and is updated with date 15 days from date of issue.


Working Screens:

1.	Please find the home screen of our Library Management system below.
![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/home_screen.JPG)
 

2.	Please find the admin login page below.
![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/admin_login.JPG)
 

3.	Please find the admin dashboard screen below. This screen consist of the privileges for admin in the form of buttons and also the list of books in the inventory with 5 books displayed at a time. The details of the books can be edited from this screen.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/admin_dashboard.JPG)

4.	Please find the “Add Admin” screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/add_Admin.JPG)

5.	Please find “Add Book” screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/add_books.JPG)

6.	Please find “Configure User” screen below. In this we will be able to delete the registered users in our application.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/configure_users.JPG)

7.	Please find “Update Admin Details” screen below. In this one admin will be the default admin which cannot be edited. Remaining admin details can be edited.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/configure_admins.JPG)

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/configure_admins_update.JPG)

 

8.	When admin is already logged in and goes to home screen please find the screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/admin_homescreen.JPG)

9.	Please find the user login screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/user_login.JPG)


10.	Please find the user dashboard screen below. This screen contains user privileges and user activity log. 

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/user_dashboard.JPG)

11.	Please find user profile update screen below.

![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/user_update_profile.JPG)
 
12.	Please find issue book screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/issue_book.JPG)

If we click on issue book then book will be issued and stock will be updated to 0 and it is no longer available for checkout.

 
13.	Please find user renew and return screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/user_return_renew.JPG)

14.	Please find user signup screen below.

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/user_signup.JPG)


15.	Please find browse books screen below. Books can be searched by title, author, category and ISBN.

 

Title search:

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/title_Search.JPG)

Author search:

 ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Working_screens/author_search.JPG)








 


Code Snippets:

Backend:

•	Please find the screenshot for index.js for backend:

      ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/index_js_backend.JPG)

•	Please find the screenshot for db.js for backend:

      ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/db_js_backend.JPG)

•	Please find the screenshot for package.js for backend:
       ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/package_json_backend.JPG)
 




•	Please find the screenshot for defaults.json for backend:

       ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/defaults_backend.JPG)

•	Please find the screenshot for admin.model.js for backend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/admin_model_backend.JPG)
 
•	Please find the screenshot for books.model.js for backend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/books_model_backend.JPG)
 
•	Please find the screenshot for logs.model.js for backend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/logs_model_backend.JPG)
 
•	Please find the screenshot for user.model.js for backend:

        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/users_model_backend.JPG)



•	Please find the screenshot for admin-controller.js for backend:

        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/admin_controller_backend.JPG)



•	Please find the screenshot for books-controller.js for backend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/books_controller_backend.JPG)
 

•	Please find the screenshot for login-controller.js for backend:

        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Backend/login_controller_backend.JPG)


Frontend:

•	Please find the screenshot for main.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/main_ts.JPG)

•	Please find the screenshot for app.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/app_component_html.JPG)
•	Please find the screenshot for app.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/app_component_ts.JPG)

•	Please find the screenshot for app.module.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/app_module_ts.JPG)


•	Please find the screenshot for app-routing.module.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/app_routing_module_ts.JPG)



•	Please find the screenshot for add-admin.component.html under admin dashboard for frontend:
 
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/add_admin_dashboard_html.JPG)


•	Please find the screenshot for add-admin.component.ts under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/add_admin_component_ts.JPG)
•	Please find the screenshot for add-book.component.html under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/add_book_component_html.JPG)
•	Please find the screenshot for add-book.component.ts under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/add_book_component_ts.JPG)
•	Please find the screenshot for find-delete-users.component.html under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/find_delete_users_component_html.JPG)
•	Please find the screenshot for find-delete-users.component.ts under admin dashboard for frontend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/find_delete_users_component_ts.JPG)
•	Please find the screenshot for update-admins.component.html under admin dashboard for frontend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_Admins_component_html.JPG)
•	Please find the screenshot for update-admins.component.ts under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_Admins_component_ts.JPG)

•	Please find the screenshot for update-books.component.html under admin dashboard for frontend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_books_component_html.JPG)

•	Please find the screenshot for update-books.component.ts under admin dashboard for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_books_component_ts.JPG)


•	Please find the screenshot for admin-login.component.html for frontend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/admin_login_component_html.JPG)

•	Please find the screenshot for admin-login.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/admin_login_component_ts.JPG)

•	Please find the screenshot for browse-books.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/browse_books_component_html.JPG)

•	Please find the screenshot for browse-books.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/browse_books_component_ts.JPG)
•	Please find the screenshot for dashboard.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/dashboard_component_html.JPG)
•	Please find the screenshot for dashboard.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/dashboard_component_ts.JPG)
•	Please find the screenshot for home.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/home_component_html.JPG) 
•	Please find the screenshot for home.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/home_component_ts.JPG)
•	Please find the screenshot for return-renew.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/return_renew_component_html.JPG)
•	Please find the screenshot for return-renew.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/return_renew_component_ts.JPG)
•	Please find the screenshot for sign-up.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/sign_up_component_html.JPG)
•	Please find the screenshot for sign-up.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/sign_up_component_ts.JPG)
 •	Please find the screenshot for update-profile.component.html for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_profile_component_html.JPG) 
•	Please find the screenshot for update-profile.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/update_profile_component_ts.JPG)
•	Please find the screenshot for user-login.component.html for frontend:
         ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/user_login_component_html.JPG)
•	Please find the screenshot for user-login.component.ts for frontend:
        ![](https://github.com/RMVarma/Library_Management_System/blob/main/Dcumentation/Frontend/user_login_component_ts.JPG)




Division of Work:

•	Admin Privileges and Documentation: Lalith Chandra Attaluri

•	User Privileges: Udaya Byreddy

•	Mongo DB Cluster, Login & Signup page: Madhu Varma Rudraraju
