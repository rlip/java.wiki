## Angular
```javascript
@Input()
recipe: Recipe;

@Output
zoomIn: EventEmitter<Recipe> = new EventEmitter();

fireZoomEvent() { // tą fukcję gdzieś wywyołać w htmlu np. (click)=fireZoomEvent()
this.zoomIn.emit(this.recipe)
}
//potem gdzieś w htmlu w elemencie można dać (zoomIn)=nazwaFunkcjiDoWykonania(recipe)
// i napisać tą funkcję już w ts/js
```

```javascript
uruchomienie
ng serve

```
## Typescript
Mamy:
* number
* string
* Bollean
* null, undefinied
* any
* void  // do zwracania
Można deklarować zmienne jako 
```javascript
let x: string | Boolean
let names: string | string[]
```


```javascript
kompilacja:
tsc ts1.ts
```


## Instalacja
```javascript

node:
sudo apt install nodejs

npm:
sudo npm install --force 

typescript:
sudo npm install -g typescript

angular cli
sudo npm install -g @angular/cli

create project:
 ng new hello-angularls

```