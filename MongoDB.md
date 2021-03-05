https://docs.mongodb.com/manual/reference/operator/query-comparison/
```
mongo // włączmay
show dbs // lista baz
use snacktime // przełączenie na baz snacktime
show collections // lista kolekcji
db.companies.drop() // usuwa baze companies
db.stats() // statystki
```
### FIND
```
db.passengers.find() // znajduje wszystko (zwraca kursor)
db.passengers.find().pretty()  // j.w. z formatowaniem
db.passengers.find().toArray() // wszystko jako array
db.passengers.find().forEach(data => {printjson(data.age)})
db.passengers.findOne({"name" : "Scott Tolib"}).hobbies
db.flightData.find({"status.description": "on-time"})

// Pola
db.passengers.find({},{name: 1}).pretty() //zwraca id i name
db.passengers.find({},{name: 1, _id: 0}).pretty() //zwraca tylko name

db.FavouriteSnack.find({"snack": "cupcake"}, {preptime: {$nin:["10m"]}}) 
db.FavouriteSnack.find({preptime: {$nin:["10m"]}}) // not in preptime 10min
db.flightData.find({distance: {$gt: 100}})
db.flightData.findOne({distance: {$gt: 100}})
```
### C_UD
```
db.FavouriteSnack.insertOne({snack: "popcorn"}) //dodaje jeden
db.FavouriteSnack.insertMany([{snack: "popcorn"}, {snack: "chocolate"}])

db.FavouriteSnack.updateOne({snack: "chocolate"},{$set: {snack: "cupcake"}}) 
db.FavouriteSnack.updateMany({preptime: "45m"},{$set: {preptime: "50m"}})
db.flightData.update({_id: ObjectId("6040dac6cb6f9b25d3d1c66e")}, {delayed: false}); //to zamienia!
db.flightData.replace({_id: ObjectId("6040dac6cb6f9b25d3d1c66e")}, {delayed: false}) // też zamienia
db.FavouriteSnack.remove({snack: "popcorn"})
db.FavouriteSnack.deleteOne({snack: "popcorn"})
db.FavouriteSnack.deleteMany({})
```
### typy
liczba - domyślnie float
```
db.numbers.insertOne({a: NumberInt(1)})
typeof db.numbers.findOne().a
```
### joiny
![lookup](https://raw.githubusercontent.com/rlip/java/master/images/lookUp.png)

### Schema Validation
![schemaVallidation](https://raw.githubusercontent.com/rlip/java/master/images/schemaVallidation.png)
```javascript
db.createCollection("posts", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["title", "text", "creator", "comments"],
            properties: {
                title: {
                    bsonType: "string",
                    description: "must be a string and required"
                },
                text: {
                    bsonType: "string",
                    description: "must be a string and required"
                },
                creator: {
                    bsonType: "objectId",
                    description: "must be an objectId and required"
                },
                comments: {
                    bsonType: "array",
                    description: "must be an array and required",
                    items: {
                        bsonType: "object",
                        required: ["text", "author"],
                        properties: {
                            text: {
                                bsonType: "string",
                                description: "must be a string and required"
                            },
                            author: {
                                bsonType: "objectId",
                                description: "must be a objectId and required"
                            }
                        }
                    }
                },
            }
        }
    }
})
```


