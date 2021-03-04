```
mongo // włączmay

show dbs // lista kolekcji

use snacktime // przełączenie na kolekcję snacktime

db.FavouriteSnack.insertOne({snack: "popcorn"}) //dodaje jeden
db.FavouriteSnack.find({}) // znajduje wszystko
