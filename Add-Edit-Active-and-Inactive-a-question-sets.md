* [Specification]()
  * [Add/Edit/Active/Inactive a question set]()
  * [Summary]()
    * [Item descriptions]()
    * [Operation]()
  * [Internal specification]()
    * [Parameters of request]()
      * [List]()
  * [Check list]()

# Specification
## Add/Edit/Active/Inactive a question set
![Question sets page](https://i.imgur.com/my8zx5f.png)
## Summary
When click on Question Set List on header, host will be redirected to this page. Host can add, edit, active or inactive question set.
### Item description
 * Item-1: Page heading.
 * Item-2: Image of question set
 * Item-3: State
 * Item-4: Create new game room button
 * Item-5: Edit question set button
 * Item-6: Title of question set.
 * Item-7: Description of question set.
 * Item-8: Add new question set button.
### Operations:
  * Item-4: On item-4 click:
    * If status of question sets is active, we will create a new game room.
      * A new game room created with Pin Code 4 numbers.
      * Move to the waiting game Screen.
    * If it is inactive, we do not create a new game room
  * Item-5: On Item-5 click:
    * Move to the edit question sets screen.
    ![Edit question set](https://i.imgur.com/pauQCL0.png)
      * If title (Item-1) or description (Item-2) of question sets  has a text longer than 100 character, an error notification will appear to anounce about the error.
      * If title (Item-1) or description (Item-2) of question sets has an  available text and short than 100 character, the title or description of the question sets will be changed to new text. 
      * ( Item-3) You can switch from active to inactive to change status of question set.
      * ( Item-4) You can change a new image for question set.
      * ( Item-5) Click save button to confirm the change or cancel to return to the first state.
   * Item-6&7: On item 6 or 7 click, display question set detail.
    ![question set detail](https://i.imgur.com/hXIbxtm.jpg)
     * Item-1: Question set selected
     * Item-2: Question group.
     * Item-3: Add new question button.
   * Item-8: On item-8 click:
      ![question set add](https://i.imgur.com/kLwChci.jpg)
     * Item-1: page heading
     * Item-2: Image of question set
     * Item-3: Add text of question set title
     * Item-4: Add text of question set description
     * Item-5: Select box status
     * Item-6: Button save and cancel
### Operations:
       * Item 2: On item-2 click: a image will be selected.
       * Item 3 & 4: If title or description of question sets has an  available text and short than 100 character,  a new title or description of the question set will be created.
       * Item 5: Set the status of question set. Default status is active.
## Internal Specification
### Parameter of request
#### List
* POST/Question_set/New

| Change type |      Parameters     |  Value  |  Note                       |  
|:------------|:--------------------|--------:|:----------------------------|  
|Add          |Title                | String  | Title of question set       |  
|Add          |Description          | String  | Description of question set |  
|Add          |Image                | String  | Image of question set       |  
|Add          |State                | Tinyint | Status of question se       |  

* POST/Question_set/Edit

| Change type |      Parameters     |  Value  |  Note                                   |  
|:------------|:--------------------|--------:|:----------------------------------------|  
|Add          |Title                | String  | New title of editing question set       |  
|Add          |Description          | String  | New description of editing question set |  
|Add          |Image                | String  | New image of editing question set       |  
|Add          |State                | Tinyint | New status of editing question set      |  

* POST/Question_set/State change

| Change type |      Parameters     |  Value  |  Note                                   |  
|:------------|:--------------------|--------:|:----------------------------------------|  
|Add          |State                | Tinyint | New status of editing question set      | 

## Check list
### Add new question set
* Success
  * Title and description of question set contains 1 to 100 characters
* Failure
  * Title and description of question set has more than 100 characters
### Edit question set
* Success
  * Title and description of question set contains 1 to 100 characters
* Failure
  * Able to perform an SQL injection attack.
  * Title and description of question set has more than 100 characters


