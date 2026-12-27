# Ticket #001 – Create a Local Standard User

## Scenario

A new employee requires a local Windows account.

The account must:
- Use the username `Mattia Frilli`.
- Be configured as a Standard User.
- Have no administrative privileges.

The password is generated specifically for this lab.

## Step 1 - Navigate to "Other users" (Altri utenti)

We find our way to `Settings` (Impostazioni) and click on the `Accounts` (Account) tab in sidebar.

<img src="../screenshots/accounts-settings.png"
  alt="Windows 11 Settings showing the Accounts tab in the sidebar."
  title="Accounts tab in the sidebar"
  width="250">

We'll see a set of settings, we click on the `Other users` (Altri utenti) setting.

<img src="../screenshots/other-users.png"
  alt="List of Accounts settings, an arrow points to the Other users setting."
  title="Other users setting"
  width="600">

## Step 2 - Add a new account to the system

Inside the Other users setting, we click on `Add account` (Aggiungi account) to enter the account creation window.

<img src="../screenshots/add-account.png"
  alt="Other users screen, an arrow points to the Add account button."
  title="Other users screen"
  width="700">

A new window will open, since we are creating a new user without a pre-existing Microsoft account, we will click on `I don't have this person's sign-in information` (Non ho le informazioni di accesso di questa persona) to continue.

<img src="../screenshots/no-sign-in-info.png"
  alt="New open window asking for a Microsoft account credentials, an arrow points to the I don't have this person's sign-in information button."
  title="Microsoft account sign-in info"
  width="600">

We are asked to create a new Microsoft account, we decline by clicking on `Add a user without a Microsoft account` (Aggiungi un utente senza account Microsoft).

<img src="../screenshots/no-microsoft-account.png"
  alt="New Microsoft account creation screen prompting for an email, an arrow points to Add a user without a Microsoft account."
  title="New Microsoft account creation prompt"
  width="600">

First we enter the name of the new user in the `Who's going to use this PC?` (Chi userà questo PC?) space, in our case `Mattia Frilli`.

<img src="../screenshots/account-name.png"
  alt="New local account creation screen asking who's going to use this PC, an arrow points to the space to fill with the user name underneath."
  title="New local account user name"
  width="600">

Now we choose a password for the new user, entering it once in the `Enter password` (Utilizzare una password sicura) space and then again just underneath.

<img src="../screenshots/account-pass.png"
  alt="New local account creation screen asking to make it secure, an arrow points to the spaces to fill with the user's password, to be entered twice, underneath."
  title="New local account user password"
  width="600">

Finally, scrolling down, we find the `In case you forget your password` (Se si dimentica la password) section, where we will need to choose three different security questions from a list and their respective answers to access the account in case the user forgets their password.

<img src="../screenshots/security-questions.png"
  alt="New local account creation screen wondering if in case you forget your password, a rectangle highlights a section with three pairs of boxes, each pair has one box asking to pick a security question and one box to fill to the answer to the chosen question."
  title="Security questions"
  width="600">

<img src="../screenshots/security-questions-list.png"
  alt="New local account creation screen displaying a choice of security questions, the first two questions have been picked and they have a blanked out answer, an arrow points to the third one that shows the list of questions we can pick from."
  title="Security questions list"
  width="600">

It's mandatory to make a choice for all three questions with their respective answers.

Clicking on `Next` (Avanti) completes the creation procedure.

## Step 3 - Check if the creation has been successful

Completing the creation procedure takes us back to the `Other users` screen.

If the creation has been successful, under the `Add account` button we should see our new user with their name.

<img src="../screenshots/account-created.png"
  alt="Other users screen, an arrow points to the newly created account with their name on display."
  title="New account created"
  width="700">

We have been asked to create a Standard User, to check if our new user is of standard type, let's click anywhere on the new account tab we have just checked and click on `Change account type` (Cambia tipo di account).

<img src="../screenshots/change-type-of-account.png"
  alt="Other users screen after clicking on the new user tab, an arrow points to the Change account type button."
  title="Change type of account"
  width="700">

A new window will open displaying the selected account and the type of user, in this case `Standard user` (Utente standard) as requested.

<img src="../screenshots/standard-user.png"
  alt="New change type of account window displaying the selected account with their name and, as pointed to by the arrow, the type of account, standard in this case."
  title="Standard user"
  width="700">
  
## Step 4 - Login to the new user

Let's login to the newly created account, first we need to sign out from our current administrator account. We head to the start menu and click on our name below.

<img src="../screenshots/start.png"
  alt="Start menu, an arrow points to our current user."
  title="Start menu"
  width="700">

A window opens, let's click on `Sign out` (Disconnetti) to get to Windows's login screen.

We should now see, in the bottom left corner, our current account and the newly created account. Let's click on the new account to reach the login screen. After entering our previously selected password, we should get our first sign-in setup. Getting past that, we find ourselves in the new user's desktop.

Let's take a look at `Settings` from this perspective. In particular, let's enter the `Accounts` tab we previously visited with our administrator account.
At the top of the window, we should already find something different: we see our newly created user name and the description `Local account` (Account locale), whereas, if we take a look at the same description from our administrator account perspective, we should also see the description `Administrator`.

<table>
  <tr>
    <td>
      <img src="../screenshots/actually-standard.png"
        alt="Account screen from the newly created account's perspective, the name of the account is displayed and the description Local account is underlined."
        title="Just local account"
        width="300">
    </td>
    <td>
      <img src="../screenshots/admin-account.png"
        alt="Account screen from the administrator account's perspective, the name of the account is displayed and the description Administrator is underlined."
        title="Also Administrator account"
        width="300"> 
    </td>
  </tr>
</table>

Furthermore, if we take a look at the Accounts settings, we will notice that the setting `Other users`, the one that has allowed us to create the new account, is missing.

<img src="../screenshots/not-admin-user.png"
  alt="List of Accounts settings from the newly created account's perspective, the Other users setting is missing."
  title="Local account's Accounts settings"
  width="600">

This confirms that the account we have created is of standard type, since the creation of new accounts on the system is a privilege reserved to the administrator.

## Step 5 - Check if the user is actually standard

We have found some evidence that the newly created user is a `Standard user`, let's now find the definitive proof that that is actually the case.
For this task we will need to open `Windows Powershell`.

Our goal is checking whether the user `Mattia Frilli` belongs to the local group of `Administrators`.

Running the following command will show us exactly which users belong to the local group of `Administrators`:
```powershell
Get-LocalGroupMember -Group "Administrators"
```
As `Mattia Frilli` does not appear in the list, the output definitively confirms that the user is not of administrator type:

```text
ObjectClass Name                          PrincipalSource
----------- ----                          ---------------
Utente      LAPTOP-MRH9GNFL\Administrator Local
Utente      LAPTOP-MRH9GNFL\Pasquale      MicrosoftAccount
```

## Result

- Local account successfully created.
- Account type verified as Standard User.
- Administrative privileges not assigned.
- Successful sign-in with the new account confirmed.

## Notes

A randomly generated password was used for this educational lab. The password is not included in this documentation for security reasons.
