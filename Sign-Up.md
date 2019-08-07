# Specification
## Sign up
![SIGN UP IMG](https://i.imgur.com/qP0jBHD.png)
## Summary
After clicking "Sign up" button, user will be redirected to this page. User need to enter username, email and password then press **Enter** or click on **Sign up** button to login to the site.
### Items description
* Item-1: Username
* Item-2: Password
* Item-3: Re-enter password
* Item-4: Email
### Operations
* When user access this page:
  * User fill in 4 items
* After user clicking **Sign up** button
  * Item-1-Error: The system check if the **Username** has been existed or not, if existed error will pop up.
  * Item-2-Error: The system check if the **Password**'s format is correct or not, if not error will pop up.
  * Item-3-Error: The system check if the **Password**'s format is correct or not and it is the same as the **Password** above, if not error will pop up.
  * Item-4-Error: The system check if the **Email**'s format is correct or not and the **Email** has been existed or not, if not error will pop up.
# Internal specification
## Parameters of request
* POST /signup

| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:| 
|    Add      |  _token   | String  | Hidden CSRF token|  
|    Add      |  username | String  | Username of user |  
|    Add      |  Password | String  | Password of user |  
|    Add      |  Re-password | String| Confirm password of user|  
|    Add      |  Email    | String  | Email of user    |  
## Restriction
- Username field: must be more than 5 characters (a ➜ z, A ➜ Z, 0 ➜ 9) and is required
- Password field: must be more than 7 characters and is required 
- Email field: must be valid email format and is required
## Checklist
| Username | Password | Re-password |  Email  |              Expectation response             |
|:--------:|:--------:|:-----------:|:-------:|:----------------------------------------------|
|   Empty  |   Empty  |    Empty    |  Empty  | Ask user to fill                              |
|    Any   |   Empty  |    Empty    |   Any   | Ask user to fill                              |
|   Empty  |    Any   |     Any     |  Empty  | Ask user to fill                              |
|  Invalid |    Any   |     Any     | Invalid | `Sign up` page with wrong format notification |
|  Invalid |    Any   |     Any     |  Valid  | `Sign up` page with wrong format notification |
|   Valid  |    Any   |     Any     | Invalid | `Sign up` page with wrong format notification |
|   Valid  |  Invalid |   Mismatch  |  Valid  | `Sign up` page with wrong format notification |
|   Valid  |  Invalid |    Match    |  Valid  | `Sign up` page with wrong format notification |
|   Valid  |   Valid  |   Mismatch  |  Valid  | `Sign up` page with mismatch notification     |
|   Valid  |   Valid  |    Match    |  Valid  | Redirect to Host homepage                     |

* Empty: Leave the fill empty.
* Any: Filled by any data.
* Invalid: An username, password or email which not following format.
* Valid: An right formatted email, password or username which is available in database.
* Mismatch: Re-password different from the one above.
* Match: Re-password same as the one above.