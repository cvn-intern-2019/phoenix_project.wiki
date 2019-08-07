# Specification
## Sign In
![SIGN UP IMG](https://i.imgur.com/7voeXrJ.png)
## Summary
After clicking "Sign in" button, user will be redirected to this page. User need to enter username and password then press **Enter** or click on **Sign in** button to login to the site.
### Items description
* Item-1: Username
* Item-2: Password
* Item-3: Captcha
* Item-4: Sign up
### Operations
* When user access this page:
  * User fill in 2 items
* After user clicking **Sign in** button
  * Item-1-Error: The system check if the **Username** has been existed or not,if not error will pop up
  * Item-2-Error: The system check if the **Password**'s is correct or not, if not error will pop up.
  * Item-3-Error: The system check if the **Captcha** is check or not
# Internal specification
## Parameters of request
* POST /signin

| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:| 
|    Add      |  _token   | String  | Hidden CSRF token|  
|    Add      |  username | String  | Username of user |  
|    Add      |  Password | String  | Password of user |  
|    Add      |      Captcha        | Captcha verify   |
## Restriction
- Username field: must be more than 5 characters (a ➜ z, A ➜ Z, 0 ➜ 9) and is required
- Password field: must be more than 7 characters and is required 
- Captcha field: Required
## Checklist
| Username | Password | Captcha  |    Expectation response                       |
|:--------:|:--------:|:--------:|:----------------------------------------------|
|   Empty  |   Empty  |  Invalid |Ask user to fill                               |
|    Any   |   Empty  |  Invalid |Ask user to fill                               |
|   Empty  |    Any   |  Invalid |Ask user to fill                               |
|  Invalid |    Any   |   Valid  |`Sign up` page with wrong format notification  |
|  Valid/Semi-valid |Mismatch | Valid |`Sign up` page with wrong format notification |
|   Valid  |    Match |    Valid      |Redirect to questionset page |


* Empty: Leave the fill empty.
* Any: Filled by any data.
* Invalid: An username or email which not following format, captcha token invalid.
* Semi-valid: An right formatted email or username which is not available in database.
* Valid: An right formatted email or username which is available in database, captcha token valid.
* Mismatch: A password different from the one given user was set.
* Match: A password same as the one given user was set.

## Sign Out
![SIGN Out IMG](https://i.imgur.com/POD8nfo.png)
## Summary
After clicking "Sign Out" button, user will be redirected to home page and can't no longer use some features require sign in 
### Items description
* Item: Sign out
### Operations
* When user click this link:
  * User will be redirected to home page and can't no longer use some features require sign in 
