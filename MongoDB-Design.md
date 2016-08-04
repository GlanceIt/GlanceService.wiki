## 1. Spot Collection

#### Create 2dSphere index 
in mongo CLI, run:

`db.spotcollection.createIndex({"location": "2dsphere"})`

the output should look like: 
`{
	"createdCollectionAutomatically" : false,
	"numIndexesBefore" : 1,
	"numIndexesAfter" : 2,
	"ok" : 1
}`

To verify that the index is created, run: 

`db.spotcollection.getIndexes()`

the output should look like: 

`[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "testDB.spotcollection"
	},
	{
		"v" : 1,
		"key" : {
			"location" : "2dsphere"
		},
		"name" : "location_2dsphere",
		"ns" : "testDB.spotcollection",
		"2dsphereIndexVersion" : 2
	}
]
`

#### Sort spots on distance 
in the mongo CLI, run:

`db.spotcollection.aggregate([{$geoNear: {near: {type: "Point", coordinates: [-117.751724, 33.650691]}, distanceField: "dist.calculated", num: 5, spherical: true}}])`

in mongo CLI, run:

`db.runCommand({geoNear: "spotcollection",  near: {type: "Point", coordinates: [-117.751724, 33.650691]}, spherical: true})`

#### Make spot index unique!
The spot index (for example "Starbucks-Irvine-1") must be unique. To guarantee this on any insert, run this in mongo CLI: 

`db.spotcollection.ensureIndex({index:1}, {unique:true});`

## 2. Rating Collection 

#### Create index for user ratings
`db.ratingcollection.createIndex({user:1, spot:1}, {unique:true});`

## 3. User Collection 

#### Create index for user id 
`db.usercollection.createIndex({userId:1}, {unique:true});` 

## 4. Image Collection 
`db.imagecollection.createIndex({Spot:1, ImageIndex:1}, {unique:true});`

Sample data: 

`{
  "_id": ObjectId("561617f9f670e86bc2693e31"),
  "spot": "Starbucks-Irvine-1",
  "imageIndex": 1,
  "imageUrl": "https://s3-us-west-2.amazonaws.com/spot-images/Spot1.png",
  "tag": "Seating",
  "uploadDate": "10-08-2015",
  "userID": "Admin2",
  "likes": 1,
  "valid": true
}`