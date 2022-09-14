### 🚧
## WARNING ABOUT USERNAMES & SYNCING

Snipe-IT considers the username of a user to be the unique identifier when syncing with LDAP/AD.

If you manually created some users, or imported them via CSV, using a non-email address style username, you are likely to create duplicate users when you subsequently sync with AD, Okta, Azure, etc.

Make sure you confirm what the username style is in the directory service you are syncing with BEFORE actually syncing for the first time.
***

For example, if your manually created or CSV imported usernames look like jane.smith (with an email value of jane.smith@yourdomain.com), you should confirm that the directory service you're syncing to uses jane.smith as a username value, OR update the usernames of your users to be consistent with what the directory service will use.

jane.smith is not the same as jane.smith@yourdomain.com, so you'll end up with duplicate users, one for jane.smith and one for jane.smith@yourdomain.com.

If you've already created your users manually or via CSV import, you can update a plain username to an email address using the following mysql command:
`UPDATE users SET username = CONCAT(username,'@yourdomain.com') WHERE username NOT LIKE '%@%' AND deleted_at IS NULL;`

*You should make sure that all of your email addresses are unique before running this command.

🚧
You must have the php-ldap extension installed for LDAP integration to work

The LDAP functionality will import any users in your LDAP/Active Directory using the LDAP sync (in People > LDAP), and will update existing users. It will also allow users to use their LDAP credentials to login to Snipe-IT.

To set up your Assets tracking installation to be able to use LDAP for user login and import, go to Admin > Settings and scroll down to the LDAP settings sections.

We never, ever write anything to your LDAP server, and a read-only administrator account can be used for these settings.

## LDAP Login Overview
When you have LDAP enabled and a user tries to login, it will first query your LDAP server with their credentials. If they authenticate successfully with your LDAP server, their local user record will be updated and they will be logged in.

If the user does not authenticate successfully against your LDAP server, their local user is NOT updated, and the system falls back to trying to authenticate them as a local (non-LDAP) account.


## Configuration
Some settings are only used during LDAP Sync, some are only used during LDAP Login, and some settings are used for both. Check the "Used For" column to determine which settings are used for which.

## ❗️
### Warning:

All LDAP attribute values except "LDAP Authentication Query" MUST be entered in all lowercase.

<html>
<body>
<!--StartFragment-->

Option | Example | Notes | Required | Used For
-- | -- | -- | -- | --
LDAP Server | ldap://ldap.example.com | The URL of the LDAP server, beginning with ldap:// or ldaps:// | Yes | All
LDAP Port | 389 | Please note there is a difference between ldaps and start-TLS for ldap.  start-TLS uses port 389, while ldaps uses port 636.  ldaps has been deprecated in favour of start-TLS for ldap.  Both encrypted (start-TLS ldap)  and unencrypted ldap (ldap) run on port 389 concurrently.Errors encountered are generally due to misunderstanding how to implement TLS-encrypted ldap. |   | All
Active Directory Domain | ad.yourdomain.com | The domain to authenticate your AD against. This is often your company email domain, but not always. We concatenate this with your user's username to execute the authentication, so if your user was janedoe, and your AD domain was mysite.com, we create the User Principal Name by combining them.This is only needed for AD (not LDAP) connections. | No | Login
Append domain name | default unchecked | In AD setups, if you're using sAMAccountName as your 'username' attribute, you definitely want this turned on.If you're using userprincipalname, you definitely want this turned off | No | Login
LDAP Bind Username | cn=read-only-admin,dc=example,dc=com | Admin username to use to connect to LDAP to search the OU for LDAP import. | Yes | Sync
LDAP Bind Password | password | Password to use when authenticating to LDAP | Yes | Sync
Base Bind DN | dc=example,dc=com | The base where the search for users will be executed. | Yes | All
LDAP Filter | &(cn=*) | The search filter for the LDAP query.For AD filter enabled users using:&(sAMAccountType=805306368)(!(userAccountControl:1.2.840.113556.1.4.803:=2))This should EXCLUDE the final enclosing parentheses. For example, &(cn=*), NOT (&(cn=*)). | Yes | Sync
Username Field | uid | The name of the field in your LDAP that you want to use for Snipe-IT username.AD: usually samaccountnameLDAP: usually uid | Yes | All
Last Name | sn | The name of the field in your LDAP to use for last name. This is often sn (for surname). | Yes | All
LDAP First Name | cn | The name of the field in your LDAP to use for first name.AD: Usually givennameLDAP: Usually cn | Yes | All
LDAP Authentication query | uid= | The LDAP query we should use to search your LDAP users. THIS IS THE ONLY FIELD THAT SHOULD BE MIXED CASE!AD: Usually sAMAccountName= | Yes | Login
LDAP Version | 3 | Version of LDAP. This is usually going to be 3 | Yes | All
LDAP Active Flag | active | Optional flag for disabled user accounts. | No | Sync
LDAP Employee Number | emp_no | Only necessary if you use a field in LDAP to store an employee number. Can otherwise be left blank. | No | All
LDAP Email | mail | LDAP field that should map to an email address for the user. | No | All

<!--EndFragment-->
</body>
</html>

For an extensive list of Active Directory filters that can help you narrow down the users you sync, check out the [documentation on Microsoft's website](https://social.technet.microsoft.com/wiki/contents/articles/5392.active-directory-ldap-syntax-filters.aspx?Sort=MostRecent).

Once your settings are entered, make sure you check the LDAP Integration checkbox to enable LDAP authentication.

Testing LDAP Settings
In Snipe-IT v4.0.10 and higher, there is an easier way to determine if your LDAP settings are correct.

Once you have entered your LDAP settings (in Admin > LDAP/AD), and you have checked the "Enable LDAP" checkbox and saved your settings, you will see two LDAP test buttons at the bottom of your LDAP Settings page.

(Click on the images below for a larger, animated demonstration if they do not play automatically.)

The first checks to make sure your LDAP binding and OU is correct, and we can search your directory. This is necessary for syncing your users via the LDAP Sync utility.



![ldap settings](https://user-images.githubusercontent.com/57526446/190152731-16c0d88e-bb9f-42ea-939e-f8e1a2240b54.gif)


The second LDAP test button attempts to actually authenticate with your LDAP server as if you were one of your users logging in, so you will need to provide a valid username and password for an LDAP user account that has permission to bind to your LDAP server. This user does not need to have searching/indexing capabilities.

![ldap auth](https://user-images.githubusercontent.com/57526446/190153102-0120b73a-0d07-49f9-af25-4041fa1d8160.gif)

Using Active Directory
If your LDAP server is an Active Directory server, make sure you check the AD checkbox on your LDAP Settings page (Admin > LDAP/AD), and add an Active Directory Domain to your settings.

<img width="794" alt="using acyive directory" src="https://user-images.githubusercontent.com/57526446/190153762-551f5ab5-510a-437e-964e-285a21ade577.png">

Assets tracking will first check to see if you've set your LDAP server as an AD server, and will then try to use whatever AD Domain you've specified. If you don't add an AD Domain, it will try to guess the user's distinguished name using the email domain you set in your settings.

In the code, that looks like this:
`if ($settings->is_ad =='1') {
    
    // Check if they are using the userprincipalname for the username field.
    // If they are, we can skip building the UPN to authenticate against AD
    if ($ldap_username_field=='userprincipalname') {
        $userDn = $username;
    } else {
        // In case they haven't added an AD domain
        if ($settings->ad_domain == '') {
            $userDn      = $username.'@'.$settings->email_domain;
        } else {
            $userDn      = $username.'@'.$settings->ad_domain;
        }
    }

} else {
    $userDn      = $ldap_username_field.'='.$username.','.$settings->ldap_basedn;
}`
LDAP Command Line Sync
LDAP syncing is available via the GUI and also available via the [LDAP Sync](https://snipe-it.readme.io/docs/ldap-sync) command line tool.





