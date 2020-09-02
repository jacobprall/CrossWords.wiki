```json
{
  "games": {
    "fdsafdasfasf": {
      "id": "ffdsafdasfas",
      "user": "ObjectId('afjkdlsalfs')",
      "wordsSent": ["ObjectId('fdsajf898')", "ObjectId('fdkaslfdsaj')"],
      "wordsGuessed": ["banana", "mountain"],
      "score": 150,
      "timer": "2020-09-01T18:31:58.350+00:00",
      "createdAt": "2020-08-31T18:31:58.350+00:00",
      "updatedAt": "2020-08-31T18:31:58.349+00:00",
      "guesses": ["ObjectId('43kj2l4k3jl')"]
    }
  },
  "guesses": {
    "43kj2l4k3jl": {
      "id": "43kj2l4k3jl",
      "game": "ObjectId('ffdsafdasfas')",
      "guessedWord": "BANANR",
      "guessIndex": 0,
      "word": "ObjectId('fdsajf898')",
      "correct": false,
      "position": [0, 2],
      "points": 17
    }
  },
  "words": {
    "fdsajf898": {
      "id": "fdsajf898",
      "answer": "PIZZA",
      "clue": "Famous Italian cuisine",
      "difficulty": 1,
      "len": 5,
      "prefixes": ["PIZ","PI","P"],
      "suffixes": ["ZZA","ZZ","Z"]
    }
  },
  "users": {
    "id": "47duf394fdh38",
    "username": "tester",
    "email": "demo@email.com",
    "password": "$2a$10$u9RSgEgCVNvJzeaKxemmnerNLY.2Iw7uVScnH9mJ7/uuQG5x/N/kG",
    "createdAt": "2020-08-31T18:31:58.349+00:00",
    "updatedAt": "2020-08-31T18:31:58.349+00:00"
  }
}
```