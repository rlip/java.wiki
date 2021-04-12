setState - mienia się to co ustawimy, pozostałe dane pozostają bez zmian

Reaxt.Componen<Props, State> 

### hooki

```
useState - używa state i robi zmienną i setera

const [page, setPage] = useState(1)

useEffect - co ma się zrobić po wyrenderowaniu

useEffect( effext() => {
          fetchRandomData(page).then(randomData => {
setPost([...post, randomData.data.title
}
}, deps[page])  // za każdym razem jak się zmieni wartość, to się wykona fetchRandomData

```

### Pobranie api
```
axis.get

```

### Nawigacja
```
npm install react-router-dom

const NavBar - () => {
   return(
<BrowserRouter>
<div> ...
<ul>
<li> 
<Navlink className="nav-link" to="/">Home</NavLink>
</li>
</div>
<Switch> //renderuje 1 pasujący
<Route path="/" exact component={App} />
</Switch>
<BrowserRouter>

);

}

```


```



### Tworzenie Projektu

```
npm create-react-app <app-name>

npm start - uruchamia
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

# API

```
npm install axios // można użyć fetcha albo tego

```
