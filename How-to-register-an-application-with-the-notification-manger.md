
1. Identify the FEB application and form that you would like to monitor for reminder notifications.
2. Launch the Registered Forms form in the Automatic Notifications application.
![](https://github.com/ChrisDawes/FEBNotificationManager/blob/master/LaunchForm.png)
3. Enter the ID of the application that you are going to monitor.
4. Click the "+" button to add a new row to the "Stages and People to Notify" table.
5. Enter the Form ID of the form that you are monitoring inside of the application (remember that an application can contain multiple forms).  This will trigger a service call to retrieve the field data of specified form.  

**Note:** If you received an error verify that you entered the correct app id and form id.

Once the service completes click the "Show Form Fields" button to see the fields.  
![](https://github.com/ChrisDawes/FEBNotificationManager/blob/master/BeforeClickShowFields.png)

Use this as a reference to fill in the rest of the fields.
![](https://github.com/ChrisDawes/FEBNotificationManager/blob/master/AfterClickShowFields.png)

6. Complete the Actor and Submitter fields.
7. Optionally setup a customized email.
8. Click OK to complete the registration of that stage.  Repeat for all the stages and actors that you want to monitor. (you can specify multiple actors per stage if desired).
9. Submit the form to complete the application registration.
