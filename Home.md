Welcome to the BillingSystem. This is my another small contribution to developers community to get started with
DotNet Core 2.1 with multitier application.
Here I have added one  menu [CustomerList] in DotNetCore default Empty template.
By clicking on that link user can do some crud operation with CustomerModel.

DB Script --


application with the following technology and components.

Architecture :
Multilayer architecture [N layered]


Technology 
1. Dot Net core 2.1
2. For good performance I have used  Dapper lite weigh ORM.
3. With Logger in your local drive [Change as per your requirements]
4. After download to run the project successfully, please change the connection string in appsettings.json file.
   Please check the following portion -
   **_**_ "ConnectionStrings": {_**_**
    **_**_"BillingdbConnection": "Data Source=<%YourDBServer%>;Initial Catalog=BillingSystem;Integrated Security=True;Connection  Timeout=60;"_**_**
  **_**_}_**_**
   
5. Development IDE, Visual Studio 2019 community version



