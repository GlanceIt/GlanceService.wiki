To insert data using command line:

1. Run 

2. Run 

`db.spotcollection.insert({ "_id" : ObjectId("55f8396599de16a96789e0e2"), "name" : "Starbucks", "index" : "Starbucks-Irvine-1", "aspects" : { "Wifi" : { "rating" : 3, "count" : 150 }, "Staff" : { "rating" : 3, "count" : 155 }, "Coffee" : { "rating" : 3, "count" : 140 }, "Seating" : { "rating" : 2.5, "count" : 180 }, "Parking" : { "rating" : 3, "count" : 105 }, "Overall" : { "rating" : 3, "count" : 206 } }, "Image" : "https://s3-us-west-2.amazonaws.com/spot-images/Spot1.png", "address" : { "Street" : "6364 Irvine Blvd", "City" : "Irvine", "State" : "CA", "Zip" : 92620 }, "Location" : { "type" : "Point", "coordinates" : [ -117.740779, 33.697333 ] } })`