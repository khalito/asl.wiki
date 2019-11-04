# Current solution structure

L2 Container view: https://liveuml.com/view/5dbff294663178088afee666

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| searchResult| GET | searchTerm | result of search in DB |
| addWord | POST | | new word added to DB |
| editWord | POST | | edited word |

Orchestration: 


# Target solution architecture
L1 System context: https://liveuml.com/view/5dbffcff663178088afee668

L2 Container view: https://liveuml.com/view/5dbff5cc663178088afee667

L3 Component view: https://liveuml.com/view/5dbffe00663178088afee669

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| /words | GET | searchTerm | result of search in DB |
| /words | POST | | new word added to DB |
| /words/{_id} | GET | | specific word retrieved from DB |
| /words/{_id} | POST | | edited word |


Orchestration: 

![](https://liveuml.com/view/5dbff5cc663178088afee667)