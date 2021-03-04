```
mongo // włączmay

show dbs // lista kolekcji

use snacktime // przełączenie na kolekcję snacktime

db.FavouriteSnack.find({}) // znajduje wszystko
db.FavouriteSnack.find({}).pretty()  // j.w. z formatowaniem

db.FavouriteSnack.insertOne({snack: "popcorn"}) //dodaje jeden
db.FavouriteSnack.updateOne({snack: "chocolate"},{$set: {snack: "cupcake"}}) 
db.FavouriteSnack.updateMany({preptime: "45m"},{$set: {preptime: "50m"}})
db.FavouriteSnack.remove({snack: "popcorn"})


```
