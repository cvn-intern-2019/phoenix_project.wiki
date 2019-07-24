# Specification
## Sign In
![SIGN UP IMG](https://i.imgur.com/NCpQntb.png)
## Summary
After clicking "Sign in" button, user will be redirected to this page. User need to enter username and password then press **Enter** or click on **Sign in** button to login to the site.
### Items description
* Item-1: Username
* Item-2: Password
### Operations
* When user access this page:
  * User fill in 2 items
* After user clicking **Sign in** button
  * Item-1-Error: The system check if the **Username** has been existed or not,if not error will pop up
  * Item-2-Error: The system check if the **Password**'s is correct or not, if not error will pop up.
# Internal specification
## Parameters of request
* POST /signin

| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:| 
|    Add      |  _token   | String  | Hidden CSRF token|  
|    Add      |  username | String  | Username of user |  
|    Add      |  Password | String  | Password of user |  

## Restriction
- Username field: must be more than 5 characters (a ➜ z, A ➜ Z, 0 ➜ 9) and is required
- Password field: must be more than 7 characters and is required 
## Checklist
| Username | Password |              Expectation response             |
|:--------:|:--------:|:----------------------------------------------|
|   Empty  |   Empty  | Ask user to fill                              |
|    Any   |   Empty  | Ask user to fill                              |
|   Empty  |    Any   | Ask user to fill                              |
|  Invalid |    Any   | `Sign up` page with wrong format notification |
|  Valid/Semi-valid |    Mismatch | `Sign up` page with wrong format notification |
|   Valid  |    Match | `Sign up` page with wrong format notification |


* Empty: Leave the fill empty.
* Any: Filled by any data.
* Invalid: An username or email which not following format.
* Semi-valid: An right formatted email or username which is not available in database.
* Valid: An right formatted email or username which is available in database.
* Mismatch: A password different from the one given user was set.
* Match: A password same as the one given user was set.

## Sign Out
![SIGN Out IMG](https://i.imgur.com/mkgkkTy.png)
## Summary
After clicking "Sign Out" button, user will be redirected to home page and can't no longer use some features require sign in 
### Items description
* Item-1: Sign out
### Operations
* When user click this link:
  * User will be redirected to home page and can't no longer use some features require sign in 
