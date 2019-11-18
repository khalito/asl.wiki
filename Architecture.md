# Current solution structure

[L1 System context](https://liveuml.com/view/5dbffcff663178088afee668)

[L2 Container view](https://liveuml.com/view/5dbff294663178088afee666)

[L3 Component view](https://liveuml.com/view/5dbffe00663178088afee669)

[L4 Code view](https://liveuml.com/view/5dc000b3663178088afee66a)

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| / | GET | | home page with search and add forms
| searchResult| GET | searchTerm | result of search in DB |
| addWord | POST | | new word added to DB |
| editWord | POST | | edited word |



# Target solution architecture
[L1 System context](https://liveuml.com/view/5dbffcff663178088afee668)

[L2 Container view](https://liveuml.com/view/5dbff294663178088afee666)

[L3 Component view](https://liveuml.com/view/5dd2668c663178088afee72d)

[L4 Code view](https://liveuml.com/view/5dd26a01663178088afee72e)

| Endpoint | Method | Parameters | Returns |
|---|---|---|---|
| / | GET | | home page with search and add forms |
| /words | GET | searchTerm | result of search in DB |
| /words | POST | | new word added to DB |
| /words/{_id} | GET | | specific word retrieved from DB |
| /words/{_id} | POST | | edited word |


[Orchestration](https://liveuml.com/view/5dd1112b663178088afee71f)
