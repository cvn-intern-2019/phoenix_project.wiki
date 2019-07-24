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
![Question page](https://i.imgur.com/IDgnUem.png)
## Summary
When click on Title of question set, host will be redirected to this page. Host can add, edit, delete question.
### Item description
  * Item-1: Question set selected
  * Item-2: Status of question set
  * Item-3: Group button create new game and edit question set.
  * Item-4: Group edit and delete the question.
  * Item-5: Question list.
  * Item-6: Add new question button.
### Operations:
  * Item-4: On group item-4 click:
    * When click edit button, host will be redirected to this page. 
      ![Edit question](https://i.imgur.com/6fhO8Ee.png)
      * Item-2: A image will be chosen or none.
      * Item-3: 
        * If content of question has a text longer than 100 character, an error notification will appear to anounce about the error.
        * If content of question has an  available text and short than 100 character, the content of question will be changed to new text.
      * Item-4: Enter 4 answers to the question. The length of the text does not exceed 100 characters.
      * Item-5: Choose a correct answer of question.
      * Item-6: 
    * If it is inactive, we do not create a new game room
  * Item-5: On Item-5 click:
    * Move to the edit question sets screen.
  
      * If title or description of question sets  has a text longer than 100 character, an error notification will appear to anounce about the error.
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


