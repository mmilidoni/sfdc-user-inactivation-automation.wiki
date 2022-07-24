# Salesforce - User Freezing and Inactivation Automation

This tool automatically freezes and inactivates Salesforce users.

Features:
* you can define the number of days after the last login date a user will get frozen;
* you can define the number of days after the last login date a user will get inactivated;
* a notification email will be sent with the list of users frozen and inactivated;
* the report `Users by Login Date` will be available after installing the package. You can subscribe it to monitor the users that are going to be frozen/inactivated;
* you can whitelist the users that will never be frozen/inactivated by this automation;
* you can exclude the profiles that will never be frozen/inactivated by this automation;   
* for security reasons, all users with `System Administrator` profile will be automatically excluded by this automation.

## Install

* Production: (TEMP, DO NOT USE) https://login.salesforce.com/packaging/installPackage.apexp?p0=04t7R000000j9Na
* Sandbox: (TEMP, DO NOT USE) https://test.salesforce.com/packaging/installPackage.apexp?p0=04t7R000000j9Na

Please note: if you use a custom domain, replace _login.salesforce.org_ with your custom domain.

## Configure

Following are the configuration steps. 

Be careful! All of them are mandatory and **must be executed in the right sequence**.

### Step 1 - Check Custom Metadata Type
1. go to Setup &rarr; Quick Find, type `Custom Metadata Types` &rarr; click `User Inactivation Setting`
2. press the button `Manage User Inactivation Setting`
3. open the record `Default`
4. update the record as per your convenience

Please note: **do not rename the record `Default`**

### Step 2 - User Whitelist
In this step you want to exclude certain users (e.g. integration users) that will be excluded by this automation.

1. add the custom fields `Exclude From Freezing Automation` and `Exclude From Inactivation Automation` to the User page layout
2. for each user you want to exclude from freezing/inactivation, open the user detail page and set the custom fields `Exclude From Freezing Automation` and `Exclude From Inactivation Automation` as `TRUE`

Please note: users with `System Administrator` profile will be automatically excluded by this automation, even if the fields above are set as `FALSE`.

### Step 3 (optional) - Customize and Subscribe to "Users by Login Date" report

1. from Salesforce UI, go to `Reports`
2. select the folder `User Freezing/Inactivation Automation`
3. open `Users by Login Date` and customize it as per your convenience
4. subscribe to the report in order to monitor the users that are going to be frozen/inactivated

### Step 4 - Schedule the job
In this step you are going to schedule the job that processes the logic to freeze/inactivate the users.

**Be Careful! Ensure that you executed all the steps above**.

1. go to Setup &rarr; Quick Find, type `Apex Classes` &rarr; click `Schedule Apex`
2. Set the following field values:
* Job Name: User Inactivation
* Apex Class: UserInactivationSchedulable_mm
* Frequency, Start, End, Preferred Start Time: as per your convenience
3. Save
