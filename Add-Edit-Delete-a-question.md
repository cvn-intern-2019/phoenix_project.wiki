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
## Add/Edit/Delete a question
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
      * Item-1: No. of questions.
      * Item-2: A image will be chosen or none.
      * Item-3: 
        * If content of question has a text longer than 100 character, an error notification will appear to anounce about the error.
        * If content of question has an  available text and short than 100 character, the content of question will be changed to new text.
      * Item-4: Enter 4 answers to the question. The length of the text does not exceed 100 characters.
      * Item-5: Choose a correct answer of question.
      * Item-6: Click save button to confirm the change or cancel to return to the first state.
    * When click delete button, The question will be deleted.
  * Item-6: On Item-6 click:
    * Move to the add new question screen (the same edit screen).
      * If content of question has a text longer than 100 character, an error notification will appear to anounce about the error, else A new content of question will be created. 
      * A image will be chosen or none
      * Enter 4 answers to the question. The length of the text does not exceed 100 characters.
      * Choose a correct answer of question.
      * Click save button to create a new question or cancel.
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

* POST/Question/Delete

| Change type |      Parameters     |  Value  |  Note                                   |  
|:------------|:--------------------|--------:|:----------------------------------------|  
|Add          |question_id          | Bigint | Id of deleting question                 | 

## Check list
### Add new question 
* Success
  * Content and answers of question contains 1 to 100 characters
  * There are 4 answers
* Failure
  * Content and answers of question has more than 100 characters
  * There are not 4 answers
### Edit question 
* Success
  * Content and answers of question contains 1 to 100 characters
  * There are 4 answers
* Failure
  * Able to perform an SQL injection attack.
  * Content and answers of question has more than 100 characters
  * There are not 4 answers
### Delete question 
* Success
  * The action has been confirmed before
* Failure
  * The action has not been confirmed before.
  * Able to perform an SQL injection attack.


