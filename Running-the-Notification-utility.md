## Utility Parameters
Usage: NotificationManager [-options]

**-host <host>** = The FEB server including the port(i.e. http://myserver.com:9080). Note: Do NOT include a trailing slash.

**-context <context>** = The application context (i.e. forms-basic). Note: OPTIONAL, if not specified then "forms-basic" will be used. Do NOT include a preceding or trailing slash.

**-dir <dir>** = The directory to save the attachments (i.e. c:\temp\myAttachments).

**-ignoreSSL <true/false>** = OPTIONAL. If true, bypass SSL verification and you must specify the protocol.

**-protocol <protocol>** = OPTIONAL. The security communication protocol to use when connecting to the server (i.e. TLS, TLSv1.2, SSL, etc).

**-usr <usr>** = The username that will be used to authenticate to the FEB REST API (i.e. cdawes@ca.ibm.com)

**-pwd <pwd>** = The password for the specified user

**-notifAPPID** <app_id> = The APP ID of the application where the notifications records are stored

**-action <action>** = Supported actions are 'deleteALL' - will delete all the notification records

**-debug** = Prints debug messages to the log file

**-days <days>** = Previous notifications that are older than x days will be deleted. Default is 30.

**-byAppID <appid>** = Used for testing a notification of a specific application id. Use this if you want to just run notifications on ONE app rather than all those registered.

**-noEmail** = Runs the utility but does not create any notifcation records and does not send emails (for debugging)

**-cfgURL <feburl>** = The URL of the FEB form that holds the config information

**-fik <fik>** = The value to use for the freedomIdentifyKey

**-usage** or **-help** or **-h** = this message