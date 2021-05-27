## Users
| column name | Data type| Details |
|---|---|---|
|ID| integer| not null, primary key|
|user_name| varchar(50)| not null, unique |
| email| varchar(50)|not null, unique|
| first_name | varchar(50)|not null|
| last_name | varchar(50)|not null |
| hashed password| varchar(50)|not null|


## Questions 
| column name | Data type| Details |
|---|---|---|
|ID| integer| not null, primary key|
|question_title | varchar(200)| not null|
|question_body | varchar(max)| not null|
|user_id| integer| not null|


## Answers
| column name | Data type| Details |
|---|---|---|
|ID| integer| not null, primary key|
|answer_body | varchar(max)| not null|
|user_id| integer| not null|
|question_id| integer| not null|


