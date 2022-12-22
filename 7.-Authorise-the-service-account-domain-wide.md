## Before the script is allowed to do anything we have to add it to the domain wide section in API Access Control
1. _**With your superadmin account**_ open [API Access Control / Domain Wide Delegation](https://admin.google.com/ac/owl/domainwidedelegation?hl=en)<br>
Only superadmin can authorise domain wide access.
2. In step 6 [we copied the unique ID of the service account](https://github.com/NoSubstitute/userDelegationWebApp/wiki/6.-Get-service-account-JSON-keys#copy-the-unique-id-to-a-note-as-we-will-use-this-in-step-7-later). We need that number value now.
3. Click **Add new**.

![image](https://user-images.githubusercontent.com/12572734/189532828-b6309bfe-64d4-4cdc-8df5-91897223d789.png)

4. Paste the unique ID in the field for **Client ID**.
5. Paste this comma separated line of scopes into the field of **OAuth scopes**.
`https://www.googleapis.com/auth/gmail.settings.sharing,https://www.googleapis.com/auth/gmail.settings.basic,https://www.googleapis.com/auth/userinfo.profile,https://www.googleapis.com/auth/userinfo.email`
6. **AUTHORIZE**
7. The window should close and show you the list of domain wide authorised client ids. Your _userDelegation_ should be listed there.

![image](https://user-images.githubusercontent.com/12572734/189533160-0b26e861-2d5a-4a0e-8b5c-2a8cc1de08ee.png)

You can now close everything but the Apps Script editor.

## Add a reference to the delegated admin and password to restrict access
On line 2 of the file [code.gs](https://github.com/NoSubstitute/userDelegationWebApp/blob/main/code.gs) there are two settings which restricts access to the web app.

`if (Session.getActiveUser().getEmail() == "user.with@access.here" && e.parameter.key == "SomePasswordHere") {`

Replace _user.with@access.here_ with the email of user you are giving this web app to, and also add a password to be provided in the URL of the web app.

Only that unique user with that password will be able to access the web app. The security measure is both because there is _currently_ no limitation on which email accounts the user is allowed to delegate, but also that no unauthorised user should gain access to the web app.

Remember to adjust the user and password if/when you create more deployments of this web apps for separate admins.

[Deploy the web app](https://github.com/NoSubstitute/userDelegationWebApp/wiki/Deploy-the-web-app).