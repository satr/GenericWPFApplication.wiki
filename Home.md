Generic WPF application
## Features
* Data stored with EntityFramework data provider
* Add/edit/delete entities and save them to a database
* Extendable list of entities and their businessen and frontend
* Scan documents with [WIA](https://msdn.microsoft.com/en-us/library/windows/desktop/ms630368(v=vs.85).aspx) (Windows Image Acquisition is the still image acquisition platform)
* Save scanned documents to a database
* Send emails 
    * with attached documents
    * specifying email address or select a contact from the contact list
    * supports transfer over SSL/TSL protocols
* Settings are stored in a file
    * support of versioning - seamless upgrade to new versions without loosing settings
    * individual for each user of the computer
    * encrypt passwords
* Configure database connection
    * support of databases in a file or on a SQL server
* Customisable icons
* Example project "Frontend.App" is based on top of generic "Backend" and "Frontend.WPF" projects

