### Tworzenie Projektu

```
npm create-react-app <app-name>
```

```javascript
let countries = ['Poland', 'Germany'];
````
### Komponen klasowy:
```
import React from 'react'
class ClassComponent extends React.Component {

}
export 
```
### Komponen funkcyjny
Nowoczesne podejście
Nie trzeba od jakieś wersji dodawać import react
```
const functionalComponent = () => {
     return (


)
}

export default FunctionalComponent
```

State - istnieje w obrębie komponentu


```javascript
import {useState} from 'react'


const [items, setItems] = useState([{itemName: 'item1', quantity: 1}])

const handleAddClick = () => {
    const newItem = {
     itemsName: inputValue,
     quantity: 1
}

const newItems = [...items, newItem]
setItems(newTtems)

}



return (
         <>
              <div className="d-flex justify-content-center">
<input value={inputValue} onChange={(e:ChangeEvent<HTMLInlutElement>) => setInputValue(e.target.value)}/>
<button onClick={() -> console.log(inputValue)}>Add Item</button>
              </div>
         <>

)

```
