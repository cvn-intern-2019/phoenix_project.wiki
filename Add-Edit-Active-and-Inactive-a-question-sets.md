* [Specification]()
  * [Add/Edit/Active/Inactive a question set]()
  * [Summary]()
    * [Item descriptions]()
    * [Operation]()
  * [Internal specification]()
    * [Parameters of request]()
      * [List]()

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
 * Item-6: Question set title
 * Item-7: Question set description.
 * Item-8: Add new questions set button.
### Operations:
  * Item-4: On item-4 click:
    * If status of question sets is active, we will create a new game room.
      * A new game room created with Pin Code 4 numbers.
      * Move to the waiting game Screen.
    * If it is inactive, we do not create a new game room
  * Item-5: On Item-5 click:
    * Move to the edit question sets screen.
    ![Edit question set](https://i.imgur.com/5tS6abf.png)
      * Iftitle or description of question sets  has a text longer than 100 character, an error notification will appear to anounce about the error.
      *  If title or description of question sets has an  available text and short than 100 character, the title or description of the question sets will be changed to new text. 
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
       * Item 2: On item-2 click: a image will be selected.
       * Item 3 & 4: If title or description of question sets has an  available text and short than 100 character,  a new title or description of the question set will be created.
       * Item 5: Set the status of question set. Default status is active.
## Internal Specification
### Parameter of request
#### List
* POST/Question_set/New
```
| Change type |      Parameters     |  Value  |  Note  |  
|-------------|:-------------------:|--------:|-------:|  
|    Update   |  _token| String  | Hidden CSRF token |  
|    Update   |  email | String  | Email of user |  
```

