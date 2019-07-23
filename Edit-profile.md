* [Specification](#specification)
    * [Edit profile](#edit-profile)
    * [Summary](#summary)
        * [Item descriptions](#item-description)
        * [Operations](#operations)
* [Internal specification](#internal-specification)
    * [Parameters of request](#parameters-of-request)
* [Checklist](#checklist)

# Specification
## Edit profile
![alt](https://i.imgur.com/cn3cbqJ.png)
## Summary
When a logged in user accesses url '/editprofile', user will be redirected to this page. Server will get id from request session then searching for information from database and render for this page. User can change email then press Enter or click on Save button to save change.
### Item description
* Item-1: Username disable field.
* Item-2: Email input field.
* Item-3: Link redirect to Change password page.  
* Item-4: Checkbox Capcha.  
* Item-5: Save button.  
### Operations
* When user access this page:
    * If user has not logged in yet, this page will be redirected to home page.  
    * If user has logged in, user will be shown.  
* Item-5: When user click on, profile information will be submit.    
    * If email has existed, user will be ask to re-check and enter another email information.  
    * If user provide email field is nothing, user will be prompted to add missing fields.  
![alt](https://i.imgur.com/cn3cbqJ.png)
# Internal specification
## Parameters of request:
**List**
* POST /editprofile  

| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:|  
|    Update   |  _token| String  | Hidden CSRF token |  
|    Update   |  email | String  | Email of user |  

# Checklist
| Email |      Expectation response    |
|-------------|:-------------------:|
|    Empty   |  Ask user to fill  |
|    **Invalid**   |  Editprofile page with wrong email format notification |
|    **Valid**   |  Redirect to Editprofile |

* Empty: Leave the fill empty.
* **Invalid**: An email which not following format.
* **Valid**: An right formatted email which is available in database.