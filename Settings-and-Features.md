# RMaD Settings

RMaD is a simple tool for tracking packages and managing delivery information. It allows users to add and remove packages, arrange packages by carrier, and receive notifications and calendar invites for package updates.

The application has the following settings:

The ability to add and remove packages, with fields for tracking number, carrier, and delivery status

The ability to arrange packages by carrier, with support for USPS, DHL, UPS, and other carriers

The ability to receive notifications and calendar invites for package updates, including arrival dates and tracking information

A database of all packages up to six months, allowing users to view past deliveries

Support for up to 10 users, with the ability to create user groups for organizing and sending notifications

An email alert system for notified users when a package is arriving.

To use the application, users simply need to connect their email and the application will handle the rest. It is a simple and convenient way to stay on top of package deliveries.

For now, the following can be altered to the user's preferences: 

**Email notifications** - how often you want to be emailed, who will be emailed.

**Calendar notifications** - where to send a calendar invite.

**Groups** - what groups to assign emails from.

# RMaD Features

One of the key features of the RMaD is the ability to sort through the interface by various parameters, including carrier, arrival date, status, shipping date, and tracker ID. This allows users to easily find the information they need and keep track of their packages.

Another useful feature is the ability to generate reports and print them out. This can be useful for tracking the status of packages over time, or for providing proof of delivery to customers.

To generate reports, users can query the database using the built-in search functionality. This allows users to specify the parameters they want to search for, such as a specific carrier or arrival date, and the application will return a list of matching packages. From there, users can view detailed information about each package and even print out the report for their records.

Overall, the RMaD offers a range of useful features that make it easy to keep track of packages and generate reports. In the future, we plan to add even more features to further improve the user experience and make it even easier to manage packages. Some potential features we are considering include:

Integration with popular carrier websites, allowing users to track packages directly from the application

Mobile app support, so users can access their package information on the go

Improved search functionality, with the ability to search for packages using more detailed criteria

Additional sorting and filtering options, allowing users to customize their views and find the information they need quickly and easily

Support for additional carriers, allowing users to track packages from a wider range of providers.

After the initial release of RMaD, the team will consider adding features such as a color-coded user-friendly interface, the ability to track multiple packages at once, and the ability to add notes to individual packages.

# Data Retention and Backup

Data is retained for 6 months before being exported into a .csv to not have bloated database.  Data backup will be done every day before the application closes.