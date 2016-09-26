## 1. Add a new spot 
To add a new spot with the name **spot_name**: 

- Send a **POST** request to **/spots** with the following request body:

`{"name":"spot_name","address":{"street":"spot_street","city":"spot_city","state":"spot_state","zip":spot_zip}, "contacts":{"phone":"spot_phone", "facebook":"spot_facebook", "twitter":"spot_twitter", "instagram":"spot_instagram", "website":"spot_website"}}`

- **Note**: all the keys are case-sensitive ("name", "address", "street", ...)
- **Note**: all the address fields (street, city, state, zip) must be non-empty. Contacts can be empty (will be defaulted to empty strings)
- **Note**: the spot index will be "**spot_name-spot city-n**" (with n being the increment of the number of spots with the same name in the same city). 
- **Note**: the new spot can be accessed at **/spots/spot_name-spot_city-n**

## 2. Modify an existing spot 
To modify an existing spot with the index **spot_index**: 

- Send a **PUT** request to **/spots/spot_index** with the following request body:

`{"address":{"street":"spot_street","city":"spot_city","state":"spot_state","zip":spot_zip}, "contacts":{"phone":"spot_phone", "facebook":"spot_facebook", "twitter":"spot_twitter", "instagram":"spot_instagram", "website":"spot_website"}}`

- **Note**: all the keys are case-sensitive ("name", "address", "Street", ...)
- **Note**: all the address fields (Street, City, State, Zip) must be non-empty. Contacts can be empty (will stay unchanged)

## 3. Get spot details
To get an existing spot's details:

- Send a **GET** request to **/spots/spot_index** 

## 4. Rate a spot
To add/update **ratingUser**'s rating for **sampleSpotIndex** (example: Starbucks-Irvine-10): 

- Send a **PUT** request to **/ratings/sampleSpot** with the following request body: 

`{"user": "userId",
  "ratings": {
    "wifi": 1,
    "staff": 2,
    "coffee": 3,
    "seating": 3,
    "parking": 4,
    "overall": 5
  }
}`

- **Note**: all the keys are case-sensitive ("User", "Ratings", "Wifi", ...)
- **Note**: ratings must be whole numbers > 0 and < 5 (API will return an error otherwise)
- **Note**: ratings for all the aspects must be provided 
- **Note**: adding these ratings will automatically update the average rating of the spot **sampleSpot**

## 5. Add a new user 
To add a new user with the id **user_id**: 

- Send a **POST** request to **/users** with the following request body:

`{
"userId": "user_id", 
"firstName": "user_firstname", 
"lastName": "user_lastname",
"email": "user_email"
}`

- **Note**: all the keys are case-sensitive ("UserId", "FirstName", "LastName", ...)
- **Note**: **UserId**, **FirstName** and **LastName** must be non-empty

## 6. Modify an existing user 
To modify an existing user with the id **user_id**: 

- Send a **PUT** request to **/users/user_id** with the following request body:

`{"firstName": "user_firstname", 
"lastName": "user_lastname",
"email": "user_email"}`

- **Note**: all the keys are case-sensitive ("FirstName", "LastName", ...)
- **Note**: **FirstName** and **LastName** must be non-empty

## 7. Get spot images
To get the image URLs for the spot with index **spot_index**: 

- Send a **GET** request to **/images/spot/spot_index** 

To get images for a specific **my_tag**: 

- Send a **GET** request to **/images/spot/spot_index/tag/my_tag** 

## 8. Search spots

To get a sorted list of spots based on weighted sum of ratings: 

- Sent a **POST** request to **/search** with the following post body:
 
`{ "weights":
{
    "wifiWeight": <number>,
    "staffWeight": <number>,
    "coffeeWeight": <number>,
    "seatingWeight": <number>,
    "parkingWeight": <number>
}, 
"location": "6364 Spectrum, Irvine, CA",
"numOfResults": 5
}`

- **NOTE:** All unspecified weights will be defaulted to 1. 
- **NOTE:** If location is not specified, it will be defaulted to "38 Prism, Irvine, CA". 
- **NOTE:** Default and maximum number of results is 100.
