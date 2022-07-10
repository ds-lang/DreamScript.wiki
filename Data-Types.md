### Enums

```javascript
// Examples : 

enum theData (
  "LOW",
  "MEDIUM",
  "HIGH"
)

// the default value of the enums is 1
// you can also add the value for the enums
// Examples : 

enum theData (
  { LOW: 2 },
  { MEDIUM: 3},
  { HIGH: 4}
)
```

### Interface

```javascript

// Examples : 

interface Vehicle (
  name: String,
  price: Number
)

val myCars :
  this.name = "Honda Jazz",
  this.price = 5000000000
  getInterface(Vehicle, createProperty)

write(myCars.name)
write(myCars.price)


```

### Readonly Data

```javascript

// readonly data is useful for creating data that can only be retrieved, but cannot be changed
// Examples : 

readonly myData (
  name: "Zahir"
)

myData.prop = "Jimmy"
// Throws an Error
```