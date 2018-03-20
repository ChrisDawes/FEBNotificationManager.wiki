## Utility Parameters
Usage: NotificationManager [-options]

**-host** _host_ = The FEB server including the port(i.e. http://myserver.com:9080). Note: Do NOT include a trailing slash.

**-context** _context_ = The application context (i.e. forms-basic). Note: OPTIONAL, if not specified then "forms-basic" will be used. Do NOT include a preceding or trailing slash.

**-dir** _dir_ = The directory to save the attachments (i.e. c:\temp\myAttachments).

**-ignoreSSL** _true/false_ = OPTIONAL. If true, bypass SSL verification and you must specify the protocol.

**-protocol** _protocol_ = OPTIONAL. The security communication protocol to use when connecting to the server (i.e. TLS, TLSv1.2, SSL, etc).

**-usr** _usr_ = The username that will be used to authenticate to the FEB REST API (i.e. cdawes@ca.ibm.com)

**-pwd** _pwd_ = The password for the specified user

**-notifAPPID** _appid_ = The APP ID of the application where the notifications records are stored

**-action** _action_ = Supported actions are 'deleteALL' - will delete all the notification records

**-debug** = Prints debug messages to the log file

**-days** _days_ = Previous notifications that are older than x days will be deleted. Default is 30.

**-byAppID** _appid_ = Used for testing a notification of a specific application id. Use this if you want to just run notifications on ONE app rather than all those registered.

**-noEmail** = Runs the utility but does not create any notifcation records and does not send emails (for debugging)

**-cfgURL** _feburl_ = The URL of the FEB form that holds the config information

**-fik** _fik_ = The value to use for the freedomIdentifyKey

**-usage** or **-help** or **-h** = this message

## Sample Command

Note: You will have to update the command to point to the directory where Java is installed.  This also assumes that the .properties file is in the same directory as the jar file.

"C:\Program Files\Java\jre1.8.0_161\bin\java.exe" -Djava.util.logging.config.file=logging.properties -jar "C:\temp\GenNoteMan\GenericNotificationManager.jar" -host http://localhost:9080 -usr wasadmin -pwd wasadmin -debug -notifAPPID 928d68eb-7c08-4d86-8083-1a7eef707e8e -dir "C:\temp\GenNoteMan" -fik 1234 -days 2