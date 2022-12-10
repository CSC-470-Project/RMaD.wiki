# Development

RMaD was developed in [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) with the .NET framework of [4.7.2](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks?cid=getdotnetsdk).  Download the package of [RMaD](https://github.com/scriptkittie/RMaD/tree/main/RMaD/RMaD), Open a project or solution, and open the .snl.  If you are prompted to download [.NETFramework v. 4.6.1](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks?cid=getdotnetsdk), please do so.  Close the project, and reopen it once you have installed both versions.

To see documentation of the code, please go to Project properties-->Build-->XML documentation file, having bin\Debug\RMaD.xml file.

To ensure the SQLite database is working in the project:

Copy rmad.db from Git Project Rmad\Database folder to RMaD\RMaD\RMaD\RMaD\bin\Debug.

Right click on RMad solution in Visual Studio and click Manage Nuget Packages for solutions.

Select browser tab.

Type in search box "System.Data.Sqlite" and hit search.

Select the first result in search result and hit Install button on right side.  If it's installed, you're in the green light.

Database is now ready for use.

# Packages needed

### **System**

The System namespace is the root namespace in the .NET Framework class library. It contains fundamental classes and base classes that define commonly-used value and reference data types, events and event handlers, interfaces, attributes, and processing exceptions. The System namespace also provides access to system-level services, such as console input/output, file input/output, and network communication..  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.windows?view=windowsdesktop-7.0).

### System.Collections.Generic

The System.Collections.Generic namespace provides interfaces and classes that define generic collections, which allow users to create strongly typed collections that provide better type safety and performance than non-generic strongly typed collections. It provides classes such as List<T>, Dictionary<TKey, TValue> and others that allow users to easily create and work with strongly typed collections in C#.  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0).

### System.ComponentModel

System.ComponentModel is a namespace in the .NET Framework that contains classes that provide basic implementation of the IComponent interface and support the architecture of the component model. This namespace includes classes for attributes, type conversion, and design-time support for components. These classes are used by developers to create custom components that can be used in applications such as Windows Forms, WPF, and ASP.NET.  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-7.0).

### System.Data

System.Data is a namespace in the .NET Framework that provides access to classes that can be used to interact with data sources. It includes classes for working with data in relational databases, as well as classes for working with structured data like XML. Some of the most commonly used classes in System.Data are the DataTable class for representing data in memory, the SqlConnection class for establishing connections to SQL Server databases, and the DataSet class for representing data from multiple data sources in a single, in-memory data store. The System.Data namespace also includes classes for working with data access technologies like ADO.NET and Entity Framework..  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-7.0).

### System.Drawing

The System.Drawing namespace contains classes for working with graphics and images in .NET applications. It includes classes for basic shapes, text, and images as well as classes for rendering to the screen and printers. For example, the System.Drawing.Bitmap class can be used to load and manipulate image files, while the System.Drawing.Graphics class provides methods for drawing shapes, text, and images to a screen or printer. This namespace is commonly used in Windows Forms and WPF applications for tasks such as loading and displaying images, drawing custom controls, and printing documents.  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-7.0).

### System.Linq

The System.Linq namespace contains classes and interfaces that support language-integrated query (LINQ) operations. It provides classes and interfaces that enable querying data from various data sources such as in-memory objects, databases, and XML documents. LINQ queries provide a convenient, easy-to-use, and expressive way to access and manipulate data in these data sources. Examples of LINQ query operations include filtering, ordering, grouping, and joining data. reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.linq?view=net-7.0).

### System.Text

The System.Text namespace provides classes for encoding and manipulating strings. It includes classes for handling text encoding, such as the ASCIIEncoding class, which represents a specific encoding of characters to bytes, and the Encoding.UTF8 property, which gets an instance of UTF8Encoding. It also includes the StringBuilder class, which provides a way to build and modify strings efficiently. reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.text?view=net-7.0).

### System.Threading.Tasks

The System.Threading.Tasks library is a part of the .NET framework that provides support for creating and running tasks in parallel. It includes classes such as Task and TaskFactory that allow developers to more easily create and manage threads, which can help improve the performance and responsiveness of their applications. Task objects represent ongoing work and can be used to run code on a separate thread, allowing the main thread of an application to continue executing while the task is running in the background. This can be useful for running long-running or computationally intensive operations without blocking the UI or other critical parts of an application. reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=net-7.0).

### System.Windows.Forms

The System.Windows.Forms namespace contains classes for creating Windows-based applications that take full advantage of the rich user interface features available in the Microsoft Windows operating system. These classes include various types of controls, such as buttons, labels, and text boxes, that enable users to enter, manipulate, and view data. The namespace also includes classes for managing common dialog boxes, such as those used for file open and save operations, as well as classes for printing documents and graphics. In short, System.Windows.Forms provides a comprehensive set of tools for building user-friendly Windows applications in C#.  reference to the library [here](https://learn.microsoft.com/en-us/dotnet/api/system.windows.forms?view=windowsdesktop-7.0).

### Google.Apis.Auth.OAuth2

The Google.Apis.Auth.OAuth2 package is a C# package that provides classes and methods for authenticating with Google APIs using OAuth 2.0. OAuth 2.0 is an open standard for authorization that enables applications to securely access resources from Google and other services.

To use the Google.Apis.Auth.OAuth2 package, a developer must first create a Google API project and enable the API(s) that they want to use. They can then use the package to authenticate with the API(s) and access the authorized resources.

The package provides classes for representing OAuth 2.0 credentials, such as ClientSecrets and UserCredential. It also provides methods for performing common tasks related to OAuth 2.0 authentication, such as generating authorization URLs and exchanging authorization codes for access tokens. reference to the library is [here](https://developers.google.com/api-client-library/dotnet/guide/aaa_oauth).

### Google.Apis.Calendar.v3 

The Google.Apis.Calendar.v3 package is a C# package that provides classes and methods for interacting with the Google Calendar API. The Google Calendar API allows developers to integrate their applications with Google Calendar, allowing them to create, read, update, and delete events on a user's Google Calendar.

The Google.Apis.Calendar.v3 package provides classes for representing the various data types used by the Calendar API, such as Event, Calendar, and CalendarList. It also provides classes for representing the various requests and responses used by the API, such as EventsResource, CalendarsResource, and CalendarListResource. These classes can be used to construct requests to the API and interpret the responses returned by the API.

In addition, the package provides a CalendarService class that can be used to access the API's various endpoints and perform actions on a user's calendar. For example, the CalendarService class provides methods for creating, updating, and deleting events, as well as methods for managing calendars and calendar lists. reference to the library is [here](https://googleapis.dev/dotnet/Google.Apis.Calendar.v3/latest/api/Google.Apis.Calendar.v3.html).

### Google.Apis.Calendar.v3.Data

The Google.Apis.Calendar.v3.Data package is a C# package that provides classes for representing the data types used by the Google Calendar API. The Google Calendar API allows developers to integrate their applications with Google Calendar, allowing them to create, read, update, and delete events on a user's Google Calendar.

The Google.Apis.Calendar.v3.Data package provides classes for representing the various data types used by the Calendar API, such as Event, Calendar, and CalendarList. These classes define the structure of the data returned by the API and can be used to access the data in a strongly-typed manner.

For example, an Event class may have properties such as Summary, Start, and End, which correspond to the summary, start time, and end time of an event on a user's calendar. A Calendar class may have properties such as Summary and TimeZone, which correspond to the summary and time zone of a calendar. reference to the library [here](https://googleapis.dev/dotnet/Google.Apis.Calendar.v3/latest/api/Google.Apis.Calendar.v3.Data.html).

### Google.Apis.Services
The Google.Apis.Services package is a C# package that provides a base class for accessing Google APIs. The package provides a BaseClientService class that can be used as the base class for a service that accesses a specific Google API.

To use the BaseClientService class, a developer must create a class that derives from BaseClientService and provides the appropriate configuration for accessing the API. This derived class can then be used to access the API's various endpoints and perform actions on the API.

The BaseClientService class provides methods for executing HTTP requests to the API, such as Get, Post, Put, and Delete. It also provides methods for paginating through large result sets returned by the API, such as ListNext and ListAll.  reference to the library [here](https://developers.google.com/apis-explorer)

# Classes 
### RMaD

This is our main program and application.  We have created classes in this program that are are linked and work with the other classes.  You will see ```RMaD.Classes;``` as an import, this is referencing our RMaD class in the project.

### UxForm

This is the backend code of our UI to users.  The UxForm class is a partial class that is a subclass of System.Windows.Forms.Form, and it defines the user interface of the program. The UxForm class has several instance variables including a System.Windows.Forms.Panel object named pnlShipments, a System.Windows.Forms.DataGridView object named dataGridViewShipment, and several System.Windows.Forms.Label and System.Windows.Forms.Button objects. The UxForm class also has several methods, including InitializeComponent() which is called by the constructor to initialize the form and its controls, and Dispose(bool disposing) which is called to clean up resources used by the form. The UxForm class uses several other classes from the System.Windows.Forms namespace to create the user interface, including System.Windows.Forms.DataGridViewCellStyle, System.ComponentModel.ComponentResourceManager, and System.Windows.Forms.ImageList.

### Form1

This is the backend code for our login screen.  This will have the username, password, submit, create an account, and help.  Methods in here will check if the login is valid, have encrypted credentials, check API and pull data, and load the UI forms. This application uses [bcrypt](https://cmatskas.com/a-simple-net-password-hashing-implementation-using-bcrypt/) for its encryption.

### AddShipment

This code is a C# Windows Forms application that allows a user to add a shipment by providing the tracking number, shipping date, arrival date, and carrier. The user can then add the shipment by clicking the "Add Shipment" button. The "Cancel" button allows the user to exit the form without saving any changes. The form includes labels, textboxes, a date picker, and buttons for the user to interact with.

### CreateAccount

This code defines a partial class called CreateAccount, which is used to create a new account. The class defines a number of user interface elements, such as labels and text boxes, which are used to collect information from the user. The user can submit the information by clicking the "Submit" button or cancel the operation by clicking the "Cancel" button.

### Authentication

The Authentication class is used for logging in and out of an application. It has three private fields: _username, _password, and _token. These fields hold the user's username, password, and token, respectively. The class also has three public properties, Username, Password, and Token, that allow access to the values of these fields.

The Authentication class has two public methods: login() and logout(). The login() method uses an instance of the DatabaseAccess class to query a SQLite database to check if the provided username and password are valid. If the login is successful, the method returns true. Otherwise, it returns false. The logout() method is a static method that can be called to log the user out of the application. It is currently empty and does not contain any implementation.

### DatabaseAccess

The DatabaseAccess class provides an interface for connecting to and interacting with a SQLite database. It has one public field, sqlConnection, which is an instance of the SQLiteConnection class that is used to establish a connection to the database.

The DatabaseAccess class has a constructor that creates a new SQLiteConnection and assigns it to the sqlConnection field. It also has two public methods: OpenConnection() and CloseConnection(). The OpenConnection() method checks the current state of the sqlConnection object and opens it if it is not already open. The CloseConnection() method does the same thing, but for closing the connection. These methods are used to ensure that the connection to the database is open when needed and closed when not in use.

### PasswordEncryption

The PasswordEncryptor class is a static class that provides a method for encrypting a string using the MD5 hash algorithm. It has one public method, MD5Hash(), which takes a string as input and returns an encrypted version of that string.

The MD5Hash() method uses the MD5CryptoServiceProvider class to create an instance of the MD5 hash algorithm. It then computes the hash of the input string and returns it as a string of hexadecimal digits. This method can be used to securely encrypt a user's password before storing it in a database.

### CalendarService

This class uses the Google Calendar API to access and display events from a user's Google Calendar. The program first authenticates the user's credentials using a private key file, and then uses the authenticated credentials to create an instance of the CalendarService class. This CalendarService instance is then used to retrieve a list of events from the user's "primary" calendar, and the details of each event are printed to the console.

The program also includes a CalendarInvite class, which provides a CreateShippingEvent method that can be used to create a new event representing a shipment. This method takes several arguments specifying details about the shipment, such as the tracking number, shipping date, and delivery date, and returns an instance of the Event class representing the new event.


### Shipment

The Shipment class is used to store information about a shipment and provide methods for working with that information. It has four private fields: _trackNumber, _dateShipped, _dateArrival, and _carrier. These fields hold the tracking number, the date the shipment was shipped, the expected arrival date, and the name of the carrier, respectively.

The Shipment class has a constructor that initializes these fields with the values provided as arguments. It also has two public methods: addShipment() and trackIDExists().

The addShipment() method adds a new shipment record to the database by executing an INSERT statement using the values of the _trackNumber, _dateShipped, _dateArrival, and _carrier fields as the values to be inserted. The method returns true if the insertion is successful and false if it fails.

The trackIDExists() method checks the database to see if a shipment with the provided tracking number already exists. It does this by executing a SELECT statement and checking the resulting SQLiteDataReader object to see if it contains any rows. If the reader has rows, it means that a shipment with the provided tracking number already exists and the method returns true. Otherwise, it returns false.

### ShippingService

The ShippingService class is used to load a list of available shipping services from a SQLite database. It has one public method, loadShippingServList(), which returns a List<string> containing the names of the shipping services.

The loadShippingServList() method creates a new SQLiteCommand object and uses it to execute a SELECT statement that retrieves the names of the shipping services from the SHIPPING_COMPANY table in the database. It then reads the results of the query into a List<string> and returns that list. This method can be used to populate a drop-down list or other UI element with the available shipping services.

### User

The User class is used to represent a user of the application and provide methods for working with user data. It has five private fields: _firstname, _lastname, _username, _password, and _email. These fields hold the user's first name, last name, username, password, and email address, respectively.

The User class has two constructors. The first takes five arguments and assigns them to the corresponding fields. The second takes only two arguments, the username and password, and assigns those to the corresponding fields.

The User class also has three public methods: addUser(), userExists(), and removeUser(). The addUser() method adds a new user to the database by executing an INSERT statement with the values of the _firstname, _lastname, _username, _password, and _email fields as the values to be inserted. The password is encrypted using the MD5Hash() method from the PasswordEncryptor class before it is inserted into the database. The method returns true if the insertion is successful and false if it fails.

The userExists() method checks the database to see if a user with the provided username or email address already exists. It does this by executing a SELECT statement and checking the resulting SQLiteDataReader object to see if it contains any rows. If the reader has rows, it means that a user with the provided username or email address already exists and the method returns true. Otherwise, it returns false.  

The removeUser() method is used to remove a user from the database. It takes a User object as its argument and uses that object to determine which user to remove from the database. The method executes a DELETE statement to remove the user from the USERS table in the database. The method does not return a value.

This method is currently unimplemented, as the code for it is incomplete. It is missing the code that constructs the DELETE statement and executes it against the database. It also does not have any error handling to catch and handle exceptions that may be thrown during the deletion process.

# Database

This application is using a SQLite database. To make this database work, you need to have the SQLite engine installed on your system and have access to the rmad.db file.

To check which version of SQLite you have installed, you can run the following command in a command prompt or terminal window:

```$ sqlite3 -version```

This will output the version number of the SQLite engine installed on your system.

To install the SQLite engine for this application, you will need to download and install the SQLite engine from the [SQLite website](https://www.sqlite.org/download.html). Once you have downloaded the appropriate package for your system, follow the instructions provided to install the SQLite engine. After installation is complete, you should be able to use the sqlite3 command in a command prompt or terminal window to access the SQLite engine and create or access databases.

# Trackhive API

Trackhive has its own seperate documentation, and can be referenced [here](https://trackhive.docs.apiary.io/#introduction/api-requirements).
