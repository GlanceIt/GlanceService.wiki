router.post('/images', function(req, res) {
    var collection = req.db.get('imagecollection');
    var body = req.body;
    var spotIndex = body.Spot;
    // find image index from DB
    var imageIndex = 2;
    var imageUrl = baseImageUrl + spotIndex + "/" + imageIndex + ".mpg";
    var tag = body.Tag;
    var uploadDate = body.UploadDate;
    var userId = body.UserId;
    var likes = body.Likes;
    var valid = body.Valid;

    if (!isImageValid(userId, firstName, lastName)) {
        return res.json({result: "Invalid image. Cannot create/update image."});
    }

    var newUser = body;
    insertImage(collection, newImage, res);
});

function isImageValid(userId, firstName, lastName) {
    if (userId && firstName && lastName) {
        return true;
    }
    return false;
}

function insertImage(collection, newImage, res) {
    collection.insert({UserId:newUser.UserId}, newImage, function(err,docs){
        if (err) {
            console.log(err);
            console.log('Could not insert image');
            res.json({ result: 'Could not insert image'} );
        } else {
            console.log("Inserted image [" + newImage.imageUrl + "] for spot [" + newImage.Spot + "]");
            res.send(newImage);
        }
    });
}
