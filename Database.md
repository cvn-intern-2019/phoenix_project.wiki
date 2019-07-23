* [Specification](#specification)
  * [Class diagram](#class-diagram)
  * [Tables](#Tables)
    * [questions](#table-questions)
    * [questionsets](#table-questionsets)
    * [user](#table-users)
    * [user_seats](#table-user-seats)
    
# <a name="specification">Specification</a>
## <a name="class-diagram">Class diagram</a>
![alt text](https://i.imgur.com/QfE2Ha6.png)
## <a name="tables">Tables</a>
### <a name="table-questions">Questions</a>

```
CREATE TABLE `questions` (
  `question_id` bigint(20) NOT NULL AUTO_INCREMENT,
  `question_content` nvarchar(100) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `question_answer1` nvarchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `question_answer2` nvarchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `question_answer3` nvarchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `question_answer4` nvarchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `question_answercorrect` tinyint(1) NOT NULL,
  `questionset_id` bigint(20) NOT NULL,
  PRIMARY KEY (`question_id`),
  KEY `Q-QS_idx` (`questionset_id`),
  CONSTRAINT `Q-QS` FOREIGN KEY (`questionset_id`) REFERENCES `questionsets` (`questionset_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### Description
- This table stores values of question. Each question includes:
    - `question_id`: bigint(20), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `question_content`: varchar(100), Question.
    - `question_answer`: nvarchar(50), answer for question.
    - `question_answercorrect`: tinyint(1), correct answer for question.
    - `questionset_id`: bigint(20), id of questionset.



### <a name="table-questionsets">questionsets</a>

```
CREATE TABLE `questionsets` (
  `questionset_id` bigint(20) NOT NULL AUTO_INCREMENT,
  `questionset_title` nvarchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `questionset_description` nvarchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `questionset_image` varchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci DEFAULT NULL,
  `questionset_state` tinyint(1) NOT NULL,
  PRIMARY KEY (`questionset_id`)
) ENGINE=InnoDB AUTO_INCREMENT=10013 DEFAULT CHARSET=utf8;
```

#### Description
- This table stores the question sets. Each group includes:
    - `questionset_id: bigint(20), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `questionset_title`: nvarchar(45), the title of the question set.
    - `questionset_description`: nvarchar(45), description of question set.
    - `questionset_image`: varchar(45), image of question set.
    - `questionset_state`: tinyint(1), state of question set.


### <a name="table-users">users</a>

```
CREATE TABLE `users` (
  `user_id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_username` varchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `user_password` varchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  `user_email` varchar(45) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `user_username_UNIQUE` (`user_username`),
  UNIQUE KEY `user_email_UNIQUE` (`user_email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### Description
- This table stores the values of users. Each user includes:
    - `user_id`: bigint(20), id value, this value is auto increment so that you don't need to input it when you want to insert a new row.
    - `user_username`: varchar(45), the name of that user.
    - `user_password`: varchar(45), the password which had been encoded.
    - `user_email`: varchar(45), the email of user.

### <a name="table-user-seats">user_seats</a>

```
CREATE TABLE `user_seats` (
  `user_id` int(10) unsigned NOT NULL,
  `seat_map_id` int(10) unsigned NOT NULL,
  `x` smallint(6) NOT NULL,
  `y` smallint(6) NOT NULL,
  KEY `user_seats_user_id_foreign` (`user_id`),
  KEY `user_seats_seat_map_id_foreign` (`seat_map_id`),
  CONSTRAINT `user_seats_seat_map_id_foreign` FOREIGN KEY (`seat_map_id`) REFERENCES `seat_maps` (`id`) ON DELETE CASCADE,
  CONSTRAINT `user_seats_user_id_foreign` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf32 COLLATE=utf32_vietnamese_ci;
ALTER TABLE `user_seat`
  ADD PRIMARY KEY (`user_id`,`seat_map_id`);
```

#### Description
- This table stores the values of the user positions on each seat map. Each row includes:
    - `user_id`: int(10), the id of the user.
    - `seat_map_id` : int(10), id of the seat map.
    - `x`: smallint(6), the X coordinate of that user's position on that seat map (1 ~ 0.01%).
    - `y`: smallint(6), the Y coordinate of that user's position on that seat map (1 ~ 0.01%).
- When you delete a user or a seat map, all of its user_seat will be deleted too.
