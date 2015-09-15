Before you can use PyzanoFSIC you will need to have a couple of reaources available. 
* Python MySQLDb module is used for storing File System details for hosts.
* Python simplejson module is used for parsing communication with VirusTotal API
* You will also need to have access to a MySQL Database. This can be either local, or remote. If it is remote you will need to log in to that system to initialize the database.
* To use the email notifications you will need to provide a valid Gmail address for Pyzano to log into. This is because Pyzano uses the Gmail SMTP mail server to avoid availability problems. The admin address does not have to be Gmail, though. 
* You will need a VirusTotal.com account and API key to submit hashes or files.