## 1. Add a new spot 
To add a new spot with the name **spot_name**: 

- Send a **POST** request to **/spots** with the following request body:

`{"name":"spot_name","address":{"Street":"55 Spectrum Center Dr","City":"Irvine","State":"CA","Zip":92618}, "Contacts":{"Phone":"(949)323-8374", "Facebook":"www.facebook.com", "Twitter":"www.twitter.com", "Instagram":"www.instagram.com", "Website":"Starbucks.com"}}`

- **Note**: all the keys are case-sensitive ("name", "address", "Street", ...)
- **Note**: all the address fields (Street, City, State, Zip) must be non-empty. Contacts can be empty (will be defaulted to empty strings" 
- **Note**: the spot index will be "spot name" + "-" + "spot city" + "-" + n (index of this spot name in this city). So the new spot can be accessed at **website/spots/spot_name-spot_city-n**



## 2. Rate a spot
To store **ratingUser**'s rating for **sampleSpot**: 

- Send a **POST** request to **/ratings/sampleSpot** with the following request body: 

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

- **Note**: all the keys are case-sensitive ("User", "Ratings", "Wifi", ...)
- **Note**: ratings must be > 0 and < 5 (API will return an error otherwise)

