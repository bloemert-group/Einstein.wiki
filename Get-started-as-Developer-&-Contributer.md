This document is a quick guideline for installing and running Einstein application as Developer/Contributer from Visual Studio.

## **Requirements**
1. SQLServer 2014 or higher
   * Make sure your Server allows both Windows and SQL Server Authentication!
   * Create a dedicated “Einstein” login that uses SQL Authentication
   * Make sure your “User Mapping” is OK!
   * Via “SQLServer 201x Configuration Manager” add/set allowing TCP-IP connections for both 32 and 64 bits Server and Client.
2. Microsoft SQL Server Data Tools (SSDT) 
   * Download and install: https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt?view=sql-server-2017
3. SQL Server Management Studio!
   * Download and install: https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017
4. Visual Studio 2017 - Version 15.8.5
   * Download and install: https://visualstudio.microsoft.com/vs/
5. Dotnet core 2.+ (Currently 2.1)
   * Download and install: https://dotnet.github.io/
6. Node js (npm)
   * Download and install: https://nodejs.org/en/download/current/

## **Setup step 1: Installing User / Environment specific settings file**
Because we don’t want security data like connection strings and Password Salt publicly available, we introduced an (Windows)User specific setting file that’s located outside the git repository:
“C:\Users\Your Username\AppData\Roaming\Einstein.WebAPI\appsettings.Develop.json”
Note: “AppData” is a hidden folder!

Setup example / syntax file for appsettings.Develop.json:
    {
        "ConnectionStrings": {
            "DefaultDB": "Server=<ServerName>;Database=Einstein;User Id=<UserName>;Password=   <Password>;MultipleActiveResultSets=True",
            "LogDB": "Server=<ServerName>;Database=Einstein;User Id=<Username>;Password=<Password>;Connection Timeout=1;"
        },

       "Configurations": {

           "Einstein.WebAPI": {
               "ConnectionStrings": {
                   "Default": "DefaultDB"
                 },

               "PasswordSalt": "<Your Password Salt e.g. h@m&e99s!>",

               "WebRoot": "<Runtime Root directory(Must be an existing directory!)>",
               "ContentRoot": "<Runtime Root directory(Must be an existing directory!)>",
               "Environment": "Development",

               "URLs": [
                   "http://+:8088"
               ],
               "BaseModulePath": {
                    "Value": "/api"
               },

               "CORSAllowedOriginBase": "<Your RestAPI Url e.g. http://localhost:13940>"
            }
        }
    }

## **Setup step 2: Adding first user via Database**
For the Einstein application to work properly you need a valid user account. To create such an account you need to insert a new user using a known password salt and a known Hashed password into Einstein's Users table:
   * Password Salt: h@m&e99s!
   * Password: Welcome01!
   * Password Hashed: 2d939dc464355d2635ab534627e07514d724a9123537b791a291c6fc0c5f3fabe5f0694ad9f0d771e85ada972e7e2c677f632e870b9755bfe6f947114e23432d

You can use beneath SQL script for this:

`    INSERT INTO [dbo].[Users]
               ([Deleted]
               ,[Active]
               ,[Login]
               ,[PasswordData]
               ,[Firstname]
               ,[Lastname]
               ,[Email])
         VALUES
               (0
               ,1
               ,'admin'
        ,'2d939dc464355d2635ab534627e07514d724a9123537b791a291c6fc0c5f3fabe5f0694ad9f0d771e85ada972e7e2c677f632e870b9755bfe6f947114e23432d'
               ,'Administrator'
               ,''
               ,'admin@bloemert.com')
    GO`

## **Setup step 3: GIT Checkout Develop branch**
Use your favorite GIT client to checkout the "develop" branch or your own dedicated branch (if you are a Contributor on this project!)

## **Setup step 4: (Re)Build whole Solution inside Visual Studio 2017**
You are now ready to build the Einstein.sln Visual Studio 2017 solution file.
* Make sure that you have "Debug" as Solution Configuration and "x64" as Solution Platform!
* Make sure that you have the "...\Einstein.WebUI\wwwroot\dist" created! (Git can not handle empty directories...)
* (Re)Build the whole solution

When Einstein.WebUI project returns with error(s) about webpack.js not being present run from command line (cmd) the following statement inside the Einstein.WebUI folder:
    `npm install`
(Re)Build the Einstein.WebUI project.

## **Setup step 5: Run Einstein from Visual Studio 2017**
Use "Multiple Startup Projects" by clicking under right mouse on Solution "Set Startup Projects...": 
* Einstein.WebAPI --> Start
* Einstein.WebUI --> Start without debugging

Click Run or hit F5....
After a few minutes you should be able to login in using above username and password: admin / Welcome01!

For contributing your code changes you can either use a Forked repository and create a Pull request from there or ask through an issue to add a change.



