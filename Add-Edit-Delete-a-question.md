* [Specification]()
  * [Add/Edit/Delete a question]()
  * [Summary]()
    * [Item descriptions]()
    * [Operation]()
  * [Internal specification]()
    * [Parameters of request]()
      * [List]()
  * [Check list]()

# Specification
## Add/Edit/Delete a new question
![Question page](https://i.imgur.com/hXIbxtm.jpg)
## Summary
When click on Title of question set, host will be redirected to this page. Host can add, edit, delete question.
### Item description
  * Item-1: Question set selected
  * Item-2: Question group.
  * Item-3: Add new question button.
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
* POST/Question/New

| Change type |      Parameters     |  Value  |  Note                       |  
|:------------|:--------------------|--------:|:----------------------------|  
|Add          |Content              | String  | Content of question         |  
|Add          |Answer1, 2, 3, 4     | String  | Answer of question          |  
|Add          |Answer correct       | Tinyint | Answer correct of question  | 
|Add          |Image                | String  | Image of question           |  


* POST/Question/Edit

| Change type |      Parameters     |  Value  |  Note                                   |  
|:------------|:--------------------|--------:|:----------------------------------------|  
|Add          |Content              | String  | New content of editing question         |  
|Add          |Answer1, 2, 3, 4     | String  | New answer of editing question          |  
|Add          |Answer correct       | Tinyint | New answer correct of editing question  | 
|Add          |Image                | String  | New image of editing question           | 

* POST/Question/State change

| Change type |      Parameters     |  Value  |  Note                                   |  
|:------------|:--------------------|--------:|:----------------------------------------|  
|Add          |question_id          | Tinyint | Id of deleting question                 | 

## Check list
### Add new question 
* Success
  * Content and answers of question contains 1 to 100 characters
  * There are 4 answers
* Failure
  * Content and answers of question set has more than 100 characters
  * There are not 4 answers
### Edit question 
* Success
  * Content and answers of question contains 1 to 100 characters
  * There are 4 answers
* Failure
  * Able to perform an SQL injection attack.
  * Content and answers of question set has more than 100 characters
  * There are not 4 answers
### Delete question 
* Success
  * The action has been confirmed before
* Failure
  * The action has not been confirmed before.
  * Able to perform an SQL injection attack.


