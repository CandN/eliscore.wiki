`GET api/v1/matches`

Returns all matches, response:
```
{
  "data": [
    {
      "player2_score": 3,
      "player2": {
        "id": 2,
        "full_name": "Joe Doe",
        "email": "joe.doe@mail.com"
      },
      "player1_score": 2,
      "player1": {
        "id": 1,
        "full_name": "Jane Doe",
        "email": "jane.doe@mail.com"
      },
      "id": 1,
      "accepted": false
    }
  ]
}
```

`POST /api/v1/matches`
Creates a Game Match based on params:
```
player1:
score1:
player2:
score2:
```