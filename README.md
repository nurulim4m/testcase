Test ID: 001

Category : Mobile apps and Web apps
Automation status :  Yes

Test Title: Test success user Identification login

Description: Test success user Identification login

Steps to reproduce:

- input valid username
- Tap next button

Expected result: 
- The system calls /user/who and successfully identifies the Tenant ID and redirects the user to the appropriate Microsoft Login URL.



Test ID: 002

Category : Mobile apps and Web apps
Automation status :  Yes

Test Title: Test verify Microsoft SSO Authentication

Description: Test verify Microsoft SSO Authentication

Steps to reproduce:

-  input correct password on microsoft login screen

Expected result: 
- Microsoft returns a valid token; the system calls /user/me and displays the user profile (Name, Role, Photo).



Test ID: 003

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify success get Master Data 

Description: Test verify success get Master Data 

Steps to reproduce:

-  check API call API/tenant/master.

Expected result: 
- The system gets a list of master data endpoints that need to be downloaded (locations, areas, employees, forms, etc.).

  


Test ID: 004

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify success get all data success login

Description: TTest verify success get all data success login

Steps to reproduce:

-  check screen and API//user/who, API//user/me,  API /tenant/master

Expected result: 
- Should be success get response data 200


Test ID: 005

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify restart prompt afer success get data

Description: Test verify restart prompt afer success get data

Steps to reproduce:

-  Wait until all data is downloaded for the first time.

Expected result: 
- Should be A pop-up/dialog appears asking the user to restart the application so that the master data can be fully applied.




Test ID: 006

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify login using invalid credential

Description: test verify login using invalid credential

Steps to reproduce:

-  input invalid username

Expected result: 
- Should be An error message "User not found" or "Invalid Tenant" appears and is not directed to the Microsoft login.




Test ID: 007

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify login mode offline

Description: Test verify login mode offline

Steps to reproduce:

- After restarting, enter Offline mode.
- Open the menu that requires Master Data (e.g., Select Location).

Expected result: 
- Should be All downloaded data (locations, employees, etc.) is fully available even without an internet connection.





Test ID: 008

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Dynamic Form Rendering

Description: Test verify Dynamic Form Rendering

Steps to reproduce:

- Open the Equipment Inspection menu.
- Click the plus (+) button.
- Select/Enter the Form Code.

Expected result: 
- Should be The application successfully loads the template from the local database and renders the fields according to type (Text, Date, Select, etc.).



Test ID: 009

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Max Field Limit (50 Fields) for type field

Description: Test verify Max Field Limit (50 Fields) for type field

Steps to reproduce:

- Use the Form Code with a 50-field configuration.
- Scroll from top to bottom.

Expected result: 
- Should be The application does not crash or lag. All 50 input components are displayed with correct labels.



Test ID: 010

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Input Select & Radio Validation

Description: Test verify Input Select & Radio Validation

Steps to reproduce:

- Klik Input Select.
- Klik Input Radio.

Expected result: 
- Should be Select displays a list of valid options. Radio buttons display a maximum of four options, and you can only select one.




Test ID: 011

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Image Picker Functionality

Description: Test verify Image Picker Functionality

Steps to reproduce:

- Click on the Image Picker field.
- Take a photo using the camera or select from the gallery.

Expected result: 
- Should be Photos are attached as thumbnails. Make sure the app requests camera/storage permissions.




Test ID: 012

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Offline Submission 

Description: Test verify Offline Submission 

Steps to reproduce:


- Turn off your internet connection (Airplane Mode).
- Fill out the form completely and click Submit.

Expected result: 
- Should be The data is saved to Local Storage. The form appears in the "Previous Submissions" list with a status indicator of "Waiting for Sync."





Test ID: 013

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify View Previous Submissions List

Description: Test verify View Previous Submissions List

Steps to reproduce:


- Open the Equipment Inspection main page.

Expected result: 
- Should be Displays a list of inspection history (ID, Date, Form Code) retrieved from the local database.




Test ID: 014

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Data Persistence on App Close

Description: Test verify Data Persistence on App Close

Steps to reproduce:

- Fill in some of the fields in the form.
- Force close the application.
- Reopen the same form.
Expected result: should be Previously entered data is not lost (Auto-save draft).


Test ID: 014

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify Date Picker Boundary

Description: Test verify Date Picker Boundary

Steps to reproduce:

1. Click Input Date Picker.
2. Select a past or future date.

Expected result: should be The calendar appears smoothly and the date format (DD/MM/YYYY) is consistent with the database.



Test ID: 015

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	create Hazard: Mandatory Validation negative case

Description: Test verify	create Hazard: Mandatory Validation negative case

Steps to reproduce:

1. Open the Hazard menu > Click Report.
2. Leave the mandatory fields (Location, Evidence, etc.) blank.
3. Click Submit.

Expected result: should be An error message appears for each mandatory field. The submit button does not process the data.



Test ID: 015

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	success Create Hazard: Default PIC

Description: Test verify	success Create Hazard: Default PIC

Steps to reproduce:

1. Open a new Hazard form

Expected result: should be The PIC field is automatically filled (pre-selected) with the name of the Reporter who is currently logged in.





Test ID: 016

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Submission & Task Generation

Description: Test verify	Submission & Task Generation

Steps to reproduce:

1. Fill in all mandatory fields.
2. Click Submit.

Expected result: should be The system creates a new Hazard entry and The system automatically creates one Follow-up Task assigned to the PIC.




Test ID: 017

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Notification Broadcast

Description: Test verify	Notification Broadcast

Steps to reproduce:

1. Send a Hazard report to Area "A".

Expected result: should be The PIC receives a new task notification and All personnel registered in Area "A" receive a hazard alert notification.




Test ID: 018

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Follow-up Task: Dynamic Co-Observer

Description: Test verify	Follow-up Task: Dynamic Co-Observer

Steps to reproduce:

1. Open the follow-up task as PIC.
2. Click the (+) button in the Co-Observer field.

Expected result: should be A new Select field appears for adding additional personnel. Users can add more than one Co-Observer.




Test ID: 019

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Follow-up Task: Resolution Submission

Description: Test verify	Follow-up Task: Resolution Submission

Steps to reproduce:

1. Enter the Evidence (Photos), Resolution Date, and Co-Observer.
2. Click Submit Task.

Expected result: should be The task was successfully completed; the Hazard status changed to "Resolved" or "Closed".



Test ID: 020

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Supervisor get Notification

Description: Test verify	Supervisor get Notification

Steps to reproduce:

1. Complete (Submit) Follow-up Task.

Expected result: should be The Direct Supervisor of the relevant area receives notification that the hazard report has been corrected.




Test ID: 021

Category : Mobile apps and Web apps

Automation status :  Yes

Test Title: Test verify	Offline Hazard Submission
Description: Test verify	Offline Hazard Submission

Steps to reproduce:

1. Turn off the internet.
2. Create a Hazard report.
3. Click Submit.

Expected result: should be The report is stored locally (sync queue). Notifications will be triggered automatically when the device is back online.
