# Current solution structure

Components: https://liveuml.com/view/5dbff294663178088afee666

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| searchResult| GET | searchTerm | result of search in DB |
| addNewWord | POST | | new word added to DB |
| editWord | POST | | edited word |

Orchestration: 


# Target solution architecture

Components: https://liveuml.com/view/5dbff5cc663178088afee667

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| words | GET | searchTerm | result of search in DB |
| words | POST | | new word added to DB |
| word | GET | _id | specific word retrieved from DB |
| word | POST | | edited word |


Orchestration: 

![](https://liveuml.com/view/5dbff5cc663178088afee667)