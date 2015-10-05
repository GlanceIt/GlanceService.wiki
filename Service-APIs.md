## 1. Rate a spot
To post "ratingUser" 's rating for "sampleSpot": 

- Send a **POST** request to **/ratings/sampleSpot** with the following request body: 

***
`{"User": "ratingUser",
  "Ratings": {
    "Wifi": 1,
    "Staff": 2,
    "Coffee": 3,
    "Seating": 3,
    "Parking": 4,
    "Overall": 5
  }
}`

- **Note**: ratings must be > 0 and < 5 (API will return an error otherwise)

