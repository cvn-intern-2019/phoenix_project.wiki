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
![Question sets page](https://i.imgur.com/xOZ8vez.png)
## Summary
When user logged, user will be redirected to this page. User can add, edit or create room with that question set.
### Item description
 * Item-1: Page heading.
 * Item-2: Add new question set button.
 * Item-3: Image of question set.
 * Item-4: Title of question set
 * Item-5: Create new game room
 * Item-6: Edit question set button
 * Item-7: Pagination question set. 
### Operations:
  * Item-2: On item-2 click:
      ![question set add](https://i.imgur.com/LI1CySZ.png)
     * Item-1: Page heading
     * Item-2 Add text of question set title
     * Item-3: Add text of question set description
     * Item-4: Image of question set
     * Item-5: Select box status
     * Item-6: Button save and cancel
### Operations:
       * Item 2 & 3: If title or description of question sets has an  available text and short than 100 character,  a new title or description of the question set will be created.
       * Item 4: On item-4 click: a image will be selected.
       * Item 5: Set the status of question set. Default status is active.
 * Item-4: On item 4 click, display question set detail.
    ![question set detail](https://i.imgur.com/ue8rnyv.png)
     * Item-1: Question set selected
     * Item-2: Add new question button.
     * Item-3: Question group.
     * Item-4: Pagination question list.
  * Item-5: On item-5 click:
    * If status of question sets is active, we will create a new game room.
      * A new game room created with Pin Code 4 numbers.
      * Move to the waiting room.
    * If it is inactive, item-4 will inactive so we can't create a new game room
  * Item-6: On Item-6 click:
    * Move to the edit question sets screen.
    ![Edit question set](https://i.imgur.com/14nBSfl.png)
      * If title (Item-2) or description (Item-3) of question sets  has a text longer than 100 character, an error notification will appear to anounce about the error.
      * If title (Item-2) or description (Item-3) of question sets has an  available text and short than 100 character, the title or description of the question sets will be changed to new text.
      * ( Item-4) You can change a new image for question set.
      * ( Item-5) Display old image of question set. 
      * ( Item-6) You can switch from active to inactive to change status of question set.
      * ( Item-7) Click save button to confirm the change or cancel to return to the list question sets.
   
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

## Check list
### Add new question set
* Success
  * Title and description of question set contains 1 to 100 characters
* Failure
  * Title or description of question set has more than 100 characters
### Edit question set
* Success
  * Title and description of question set contains 1 to 100 characters
* Failure
  * Able to perform an SQL injection attack.
  * Title or description of question set has more than 100 characters


