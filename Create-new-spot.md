Using postman (or any other tool) send a post request to: 

http://ec2-52-89-65-158.us-west-2.compute.amazonaws.com:5000/spots


With a payload like the following: 

{"name":"Starbucks","address":{"Street":"55 Spectrum Center Dr","City":"Irvine","State":"CA","Zip":92618}, "Contacts":{"Phone":"(949)323-8374", "Facebook":"www.facebook.com", "Twitter":"www.twitter.com", "Instagram":"www.instagram.com", "Website":"Starbucks.com"}}

**Note:** name and address fields are mandatory. Contacts are not!