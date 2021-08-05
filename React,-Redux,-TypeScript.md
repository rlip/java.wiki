  * [Pure components](#pure-components)
  * [Cykl życia](#cykl--ycia)
  * [Promise](#promise)
  * [Typescript, State, Onclick](#typescript--state--onclick)
    + [Operator &](#operator--)
    + [Keyof](#keyof)
    + [Pick](#pick)
    + [Exclude](#exclude)
    + [Readonly](#readonly)
    + [Partial](#partial)
    + [Omit](#omit)
  * [Typescript](#typescript)
  * [hooki](#hooki)
  * [Pobranie api](#pobranie-api)
  * [Nawigacja](#nawigacja)
  * [Komponen klasowy:](#komponen-klasowy-)
  * [Komponen funkcyjny](#komponen-funkcyjny)
  * [API](#api)
  * [Interakcje z DOM](#interakcje-z-dom)
    + [REF](#ref)
    + [CSS](#css)
    + [Moduły CSS](#modu-y-css)
    + [Portale](#portale)
  * [Struktura Projektu](#struktura-projektu)
  * [Routing](#routing)
  * [Formularze](#formularze)
  * [Metody współdzielenia logiki](#metody-wsp--dzielenia-logiki)
  * [Generyczny komponent](#generyczny-komponent)
  * [Hooks](#hooks)
    + [useState](#usestate)
    + [useEffect](#useeffect)
    + [useMemo](#usememo)
    + [useCallback](#usecallback)
    + [useRef](#useref)
- [Redux](#redux)
- [Context](#context)

### Hooks
Powinny być na górze komponentu
```javascript
const [table, setTable] = useState<Table>()

useEffect ( () => {
      const fetchData = async () => {
             const table = await getTableById(tableId)
             setTable(table)
      }, []) // z [] - wykonaj się tylko raz, bez - wykonaj się zawsze
})
--------
useEffect ( () => {
       return () => {
        // to sie wykona na unmount
         console.log(tableId)
       }
}, [tableId]

```

#### useState
React zapisuje dane w kolejności, więc nie można dać warunków przy wywołaniu useState

```javascript
this.state = {foo: 1};
+
this.setState({foo: 2});

zmienia się na:

const [foo, setFoo] = useState(1);
+
setFoo(2);

setUserInput((prevState) => {  //tak odnosimy sie do poprzedniego state
   return { ...prevState, enteredTitle: event.target.value };
});
```

#### useEffect
```javascript
componentDidMount() { doSth(); }
+
componentDidUpdate(prev) {
    if (prev.sth !== this.props.sth) {
        doSth();
    }
}

zmienia się na:
//wykonaj jeśli coś z props.sth się zmieniło (płytkie porównanie)
useEffect(() => doSth(), [props.sth]);
```

```javascript
    useEffect( () => {
         loadData();
        }, [props.orderId]
    )
//to co:
    componentDidMount() {
        this.loadData()
    }
    componentDidUpdate(prevProps: Props) {
        if (prevProps.orderId !== this.props.orderId) {
            this.loadData()
        }
    }
```

#### useMemo
Mamy jakieś drogie obliczenia, które chcemy żeby nie były wykonywane częściej niż trzeba
```javascript
// result jest wyliczany tylko
// gdy zmieni się param
const result = useMemo(
    () => expensiveComputation(param),
    [param]
)
```

#### useCallback
```javascript
// callback to nowa instancja funkcji
// tylko gdy zmieni się p2
const callback = useCallback(
    (p1) => doSomething(p1, p2),
    [p2]
)
```

#### useRef

```javascript
const freeValue = useRef(2)

function useScrollOnUpdate<T extends HtmlElement>() {
  const ref = useRef<T>(null)
  useEffect(() => {
      ref.current?.scrollIntoView({behavior: 'smoth'})
  })
  return topRef;
}
----------
const topRef = useScrollOnUpdate<>HTMLElement>()


return (
   <h2 ref={topRef} />
)

```


### Szablon komponentu
Można używać zamiast diva
```javascript
import React from 'react';

import './Card.css';

const Card = (props) => {
  const classes = 'card ' + props.className;

  return <div className={classes}>{props.children}</div>;
};

export default Card;

///////////////
.card {
  border-radius: 12px;
  box-shadow: 0 1px 8px rgba(0, 0, 0, 0.25);
}


```


### Pure components
najlepiej do komonentów wizualnych - tych które nie mają stanu
React.PureComponent - automatycznie dodaje shouldComponentUpdate, która porównuje wszystkie propsy i nie zmieni się, jak się propsy nie zmienią.
React.memo(component) - to pure component dla componentów funkcyjnych
 

### Cykl życia
* componentDidMount - wywoływany raz po pierwszym wyrenderowaniu, tu można np. przychodzące dane z api przypisać do state
* shouldComponentUpdate - jeśli zrwóci true, to przechodzi dalej
* componentDidUpdate - 
* componentWillUnmount - usinięcie z dom
* componentDidCatch - dobrze jest gdzieś to zrobić, żeby złapać błędy

```javascript
shouldComponentUpdate(nextProps, nextState){
// zwracanie false zablokuje cały update 
}
```

### Promise

```javascript
doSomethingAsync()
     .then(r => doSomthingWithResult(r)
// to samo co 

const r = await doSomethingAsycn();
doSomthingAsync(r);

```
```javascript
doSomethingAsync()
    .then(result1 => {
        return doSomethingWithResult(result1);
    })
    .then(result2 => doSomethingMore(result2))
    .catch(err => {
        doSomethingWithError(err);
    });

// to samo co 

try {
    const result1 = await doSomethingAsync();
    const result2 = await doSomethingWithResult(result1);
    await doSomethingMore(result2);
} catch (err) { 	
    doSomethingWithError(err);
}
```

### Typescript, State, Onclick
any jest przypisywany do wszystkiego, wszystko jest przypisywane do any


unknown - na górze wszytkich typów, wszystko extends unknown, ale unknown nic nie extenduje
never - na dole typów, nie zawiera żadnej wartości

#### Operator &

```javascript
type Foo = {a:string}
type Bar = {b:string}
type FooAndBar = Foo & Bar // {a:string, b:string}
```
#### Keyof
```javascript
interface MyInterface {
    a: string;
    b: number;
    c: OtherType;
}

type MyKeys = keyof MyInterface;
// jest równoważne z:
type MyKeys = 'a' | 'b' | 'c';
```
#### Pick
```javascript
type Pick<T, K extends keyof T> = {
    [P in K]: T[P];
};

type Foo = Pick<MyInterface, 'a' | 'b'>;
// jest równoważne z:
type Foo = {a: string; b: number};
```
#### Exclude
```javascript
type Foo = Exclude<'a' | 'b', 'b' | 'c'>;
// jest równoważne z:
type Foo = 'a';
foo.a = "updated"; // error
```
#### Readonly
```javascript
type Foo = {
	readonly a: string
};
const foo: Foo = {a: "initial"};
foo.a = "updated"; // error

-------------------
type Foo = {a: string};
type ReadonlyFoo = Readonly<Foo>;

// jest równoważne z:
type ReadonlyFoo = {readonly a: string};

Patrz także:
ReadonlyArray<T>
ReadonlySet<T>
ReadonlyMap<K, V>
```
#### Partial
```javascript
type Foo = {a: string, b: number};
type PartialFoo = Partial<Foo>;

// jest równoważne z:
type PartialFoo = {
    a?: string;
    b?: number;
};
```
#### Omit 
pick + exclude
```javascript
type OrderDTO = Omit<Order, 'details'> & {details: OrderDetailsDTO}
```

```javascript
-------------------------app.tsx
interface State {
    selectedOrderId?: number,
    orders: OrderInfo[]
}

class App extends React.Component<{}, State> {

    // constructor(props: {}) {  //tak też można
    //     super(props);
    //     this.state = {
    //         selectedOrderId: 1,
    //         orders: getOrdersShortInfo()
    //     }
    // }

    state: State = {
        selectedOrderId: undefined,
        orders: getOrdersShortInfo()
    }

    changeSelectedOrder = (selectedOrder: number) => {
        this.setState({
            selectedOrderId: selectedOrder
        })
    }
... 
render() {
 { !!this.state.selectedOrderId && (
    <OrderDetails orderId={this.state.selectedOrderId}/>
                            )}

}
-------------------------
interface Props {
    orders: OrderInfo[],
    onOrderSelect: (id: number) => void
}

const OrderSelectionList: React.FC<Props> = ({orders, onOrderSelect}) => {
    return (
        <React.Fragment>
            {orders.map((order) => (
                <div className="box" key={order.name} onClick={() => onOrderSelect(order.id)}>


```
### Typescript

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

### API

```
npm install axios // można użyć fetcha albo tego

```

### Interakcje z DOM
Jakiś focus na elemencie, zewnętrze komponenty.

#### REF
```
class OrderDetails extends React.PureComponent<Props> {

    topRef = React.createRef<HTMLInputElement>();
    variable = React.createRef<number>(); //zmienna, przydatna w komponentach funkcyjnych

    componentDidMount() {
        this.topRef?.current?.scrollIntoView()
    }

    componentDidUpdate(prevProps: Readonly<Props>, prevState: Readonly<{}>, snapshot?: any) {
        this.topRef?.current?.scrollIntoView()
    }

    render() {
        const order = this.props.order

        return (
            <Fragment>
                <h2 className="title is-3" ref={this.topRef}>{order.name}</h2>
```
#### CSS
```javascript
Klasyczne klasy CSS i zewnętrzne arkusze:

	import './App.css';

<div className="global-class"/>

Style inline-owe:

	<div style={{marginTop: '1em'}}>

	konwencja:
	MyComponent.containerStyle = {
	    marginTop: '1em'
	};

```
#### Moduły CSS
Zapewnienie unikatywności nazw per moduł
```javascript
	import styles
    from './MyDiv.module.css';

	.container {
	    margin-top: 1rem;
	}
	.container :global(.box) { // global - klasa globalna
        width: 100%;
     }

<div className={styles.container}>
    <div className="box"/>
</div>

```
żeby styl był częścią komponentu
```javascript
import styled from 'styled-components';

const StyledDiv = styled.div`margin-top: 1em;`;

<StyledDiv/>


OrderSelectionList.module.css
{
.box {

}
import classNames from 'classNames'
import styles form './OrderSelectionList.module.css'

className={"box" + style.box}
className= classNames("box", styles.box) // biblioteka, można dodać warunki
```
#### Portale
Umożliwiają wyjście poza gałąź drzewa DOM, w której powinien być wyrenderowany komponent:

```javascript

const Message = ({message}) => {
    return ReactDOM.createPortal(
        <p>{message}</p>,
        document.getElementById('msg')
    );
}
```

### Struktura Projektu
```
podejście 1:
PageOne
 components
   Element1.js
   Element1.test.js
   Element1.module.scss
   Element2.js
   Element2.test.js
   Element2.module.scss
 containers
   PageOneContainer.js
   PageOneContainer.test.js

podejście 2:
PageOne
  Element1
    Element1.js
    Element1.test.js
    Element1.module.scss
  Element2
    Element2.js
    Element2.test.js
    Element2.module.scss
  PageOneContainer
    PageOneContainer.js
    PageOneContainer.test.js

```

### Routing
Całą aplikację zawijamy w komponent integrujący routing z historią w przeglądarce:

```javascript
<BrowserRouter>
    <main>My app…</main>
</BrowserRouter>

W testach przyda się:

<MemoryRouter 
    initialEntries={["/tables/1"]}>
```

```javascript
<Route path="/" exact
       component={HomePage} />

<Route path="/about" 
       component={AboutPage} />

<Route path="/post/:id"
       component={PostPage} />

// odczyt w PostPage
this.props.match.params.id
```
linki w HTML
```javascript
<Link to="/about">About</Link>

<NavLink to="/post/123"
activeClassName="highlight">
Post 123
</NavLink>

// programowo
this.props.history.push("/about");
```
Mamy switch - wybiera jedną route
routy można renderować też niżej w komponentach

### Formularze

```javascript
można użyć biblioteki formik

<Field>

```

### Metody współdzielenia logiki

```javascript
// fabryka produkująca fabrykę (HOC-a)
function withHOC(opts) {
    // HOC = fabryka produkująca komponenty
    return function (Target) {
        // komponent-dekorator:
        return (props) => {
           // dodatkowa logika
           return (
             <Target {...props}/>
           )
        }
    }
}

// fabryka produkująca fabrykę (HOC-a)

const withWaiterCondition =  withRoleCondition(UserRole.waiter)
const WaiterOnlyRoute = withWaiterCondition(Route)


function withRoleCondition<T exdends object>(exceptedRole: UserRole) {
    // HOC = fabryka produkująca komponenty
    return function <T exdends object>(Target: React.ComponentType) {

       return class extends ReactComponent {
          static contentType = RoleContent
          
          render() {
             if(currentRole !== expectedRole) {
               return null;
             }
             return (
                <Target {...this.props} />
             );
           }
    }
}

```
### Generyczny komponent

```javascript
interface State<T> {
    data: T[]
}

interface Props<T> {
    loadData: () => Promise<T[]>,
    viewName: string,
    selectionList: (data: T[]) => React.ReactNode,
    detailView: (id: number) => React.ReactNode,
}

class SelectableList<T> extends React.Component<RouteComponentProps & Props<T>, State<T>> {

    state: State<T> = {
        data: []
    }

    async componentDidMount() {
        const data = await this.props.loadData()
        this.setState({data})
    }

    render() {
        return (
            <div className="columns">
                <div className="column is-one-quarter">
                    <h2 className="title is-3">{this.props.viewName}</h2>
                    {this.props.selectionList(this.state.data)}
                </div>
                <main className="column">
                    <Route path={this.props.match.url + '/:id'}
                           render={({match}) => {
                               return this.props.detailView(parseInt(match.params.id))
                           }}/>
                </main>
            </div>
        )
    }
}
///////////////////// użycie
interface State {
    orders: OrderInfo[]
    selectedOrderId?: number
}

class KitchenPage extends React.Component<RouteComponentProps, State> {

    render() {
        return (
            <SelectableList
                {...this.props}
                loadData={getOrdersShortInfo}
                viewName={"KitchenView"}
                selectionList={(data) => {
                    return <OrderSelectionList orders={data}/>
                }}
                detailView={(id) => {
                    return <OrderDetailsContainer orderId={id}/>
                }}
            />
        );
    }
}

export default KitchenPage;
```


## Redux
* gdy dużo elementów zależy od siebie
* nie, gdy jest mało interakji pomiędzy komponentami
* nie kiedy, aplikacja jest mała

 
1. Tworzymy routera (dtate/index.js)
2. opakować w app
3.
4. Tworzymy akcje (mona na poziomie modułu)


reducery - Reducer to funkcja, które przyjmuje poprzedni stan oraz akcję i zwraca zupełnie nowy stan, 
Tworzą nowy stan,
stan trafia do zasubsktypcjonowanych komponenów, 
za pomocą mapStateToProps, lub hookowej useSelector
z komponentów wychodzą eventy 
przez Action creator, który robi dispatchAction
i przekazują do stora



5. Reducery

```javascript
export function ordersReducer(orders = [], action) {
      switch(action.type) {
            case DishMarkedAsReadyAction:
                  return orders.map((order) => {
                      if(order.id === action.orderId) {
                            return orderRecer(order, action) //delegujemy do innego reducera
                       }
                       return order
                  })
            default:
                 return orders
      }
}

function orderReducer (order, action) {
             switch (action.type){
                  case DishMarkedAsReadyAction:
                        return {..order, dishes: dishesReducer(order.dishes, 
               } 

}

function disherReducer(dishes, action) {
                                     
}

function dishReducer(dishes, action) {





```

## Context




