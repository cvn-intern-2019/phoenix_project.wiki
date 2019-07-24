* [Specification](#specification)
    * [Change password](#change-password)
    * [Summary](#summary)
        * [Item descriptions](#item-description)
        * [Operations](#operations)
* [Internal specification](#internal-specification)
    * [Parameters of request](#parameters-of-request)
* [Checklist](#checklist)

# Specification
## Edit profile
![alt](https://i.imgur.com/yq1T6qm.png)
## Summary
When a logged in user accesses url '/changepassword',user will be redirected to this page.
### Item description
* Item-1: Current password.
* Item-2: New password.
* Item-3: Confirm password.  
* Item-4: Checkbox capcha.  
* Item-5: Save button.  
### Operations
* When user access this page:
    * If user has not logged in yet, user will be redirected to home page.  
    * If user has logged in, this page will be shown.  
* Item-5: When user click on, password information will be submit.    
    * If current password mismatched or confirm password does not match new password, user will be asked to re-check new password and confirm password.
    * If user provide only 1 or 2 of 3 field or empty, user will be prompted to add missing fields. 
![alt](https://i.imgur.com/yq1T6qm.png)
# Internal specification
## Parameters of request:
**List**
* POST /changepassword  

| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:|  
|    Add   |  _token| String  | Hidden CSRF token |  
|    Add   |  current-password | String  | Hidden current password |  
|    Add   |  new-password | String  | New password |  
|    Add   |  confirm-password | String  | Confirm password  |  

# Checklist
| Current password |      Current password     |  Current password  |  Expectation response  |  
|:-------------:|:-------------------:|:--------:|:-------:|  
|    Empty   |  Empty | Empty  | Ask user to fill | 
|  Only 1 of 3 fields is Empty | | |Ask user to fill |  
|    2 of 3 fields is Empty   | | |  Ask user to fill |  
|    **Mismatch**   |  Any  | Any  | Change password page with error on item-1 |  
|    **Match**   |  Any | Mismatch  | Change password page with error on item-3  | 
|   ** Match**  |  Any | Match  | Redirect to Change password page  | 

* Empty: Leave the fill empty.
* Any: Filled by any data.
* **Mismatch**: A password different from the one given user was set or confirm password different form new password.
* **Match**: A password same as the one given user was set or confirm password same as new password.