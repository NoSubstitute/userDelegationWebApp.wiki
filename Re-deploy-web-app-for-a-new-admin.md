# How to re-deploy userDelegation to new admin/s

NOTE: This deployment process will only work for users with necessary (Editor) access to the project.

## Step 1 - [Create a new service account and download credentials in a JSON](https://github.com/NoSubstitute/userDelegationWebApp/wiki/6.-Get-service-account-JSON-keys)
Each userDelegation admin needs their own service account, so their actions are logged individually in the OAuth audit log.

### Open [Service Accounts in developer console](https://console.cloud.google.com/iam-admin/serviceaccounts).
The name syntax matters as the length is restricted. Don't use dots or spaces, dash is fine.

`userDelegation-new-admin-221222`

That translates to _name of application - username reference - date of creation_<br>
There is also a description for each service account, and it looks like this.

`Service account used to let new.admin delegate Gmail`

The description should be short but also descriptive. Best is to re-use the exact same syntax for every admin, and only replace the user and date references.

1. Click _CREATE SERVICE ACCOUNT_, and enter details of the new admin.
2. Click _CREATE AND CONTINUE_, and then _CONTINUE_, followed by _DONE_.<br>
You are now back in the list of service accounts.
3. Click to open the new service account.<br>
Verify that the Service account details are correct.

### Click _KEYS_, _ADD KEY_, _Create new key_.
1. Make sure it’s set to JSON and click _CREATE_.<br>
Ths JSON file should now be downloaded to your computer, and a dialogue says so.<br>
Close it.
2. Open the downloaded JSON file in a text editor, as we will copy the credentials from it to the secrets.gs file in the web app script.

## Step 2 - Replace the service account credentials in the web app script

1. Open the userDelegation Apps Script.
2. Open/Click _secrets.gs_ in the left menu. There may already be credentials from previous deployments. We will now replace them.
3. On line 8, replace the **private_key_id** with the new value from line 4 in the JSON file.<br>
This is for reference only, it has no functionality.
4. On line 12, replace the very long **private_key** from line 5 in the JSON file.<br>
Make sure to replace everything between the quotation marks. Do note that in the script they are single quotes, but in the JSON they are double. Do not replace the quotes in the script. Do not replace the entire line! Only the private key.
5. On line 13, replace the **client_email** from line 6 in the JSON file.
6. Open/click code.gs in the left menu.
7. On line 2 replace the email address with the address to the new userDelegation admin.<br>
This code will verify that the user trying to access the userDelegation web app is actually logged into the listed account.
8. Set a new password for the new admin.

### The above settings (7 & 8) are the security features of this web app, as without them anyone with the URL to the web app can list and manage delegations in your domain. You may choose to use only the user verification. If so, remove the second half of the IF line.
` && e.parameter.key == "SomePasswordHere"`

### Save the project (click the save icon).

### Click _Deploy_, _New deployment_.
1. Enter a description for this new deployment.<br>
Just like with the service account description it should refer to who the new admin is, and what the deployment is for. The original deployment says the following.

`userDelegation for mathas.advania@kunskapsskolan.se`

2. Copy that text and replace the email address with the new admin’s address.
3. Leave the other settings as is. Click _Deploy_.
4. Click the _Copy_ button to copy the Web app URL. Finish with _Done_.

Give the web app URL to the new userDelegation admin.<br>
Or wait till you've completed Step 3 and allowed some time for propagation.

If you ever need it again, you can pick it up in _Deploy_, _Manage deployments_.<br>
Each deployment has their own unique URL. Admins can’t use someone else’s URL.

## Step 3 - Add the OAuth 2 client ID to _API Access Control_, _Domain Wide Delegation_
1. Open the [service account page](https://console.cloud.google.com/iam-admin/serviceaccounts) again. Copy the OAuth 2 client ID for the new account.
2. Open [DwD in Google admin console](https://admin.google.com/ac/owl/domainwidedelegation). Click _Add new_.
3. Paste the client ID into the field for Client ID.
4. Then copy the scopes below and paste them into the field for OAuth scopes.

`https://www.googleapis.com/auth/gmail.settings.sharing,https://www.googleapis.com/auth/gmail.settings.basic,https://www.googleapis.com/auth/userinfo.profile,https://www.googleapis.com/auth/userinfo.email`

5. _Authorise_

It may take a while for the Domain wide Delegation access to propagate.<br>
Until it has propagated, the admin will see an “unknown reason” as an error message.

[Run the web app for the first time](https://github.com/NoSubstitute/userDelegationWebApp/wiki/Run-the-web-app).