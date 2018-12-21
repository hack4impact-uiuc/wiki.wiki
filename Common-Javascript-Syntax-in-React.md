# Common Javascript Syntax in React
This lists common javascript syntax that is widely used in React. Skim through this first and come back later when you forget what some of the syntaxes means. 

## Function Shortcut
```Javascript
const func = (param1) => {
  // do something
}

// same as
function func(param1) {
  // do something
}
```

## Object Deconstruction
```Javascript
const person = {
    name: "tim",
    age: 20
}
const {name, age} = person
console.log(name)
// prints "tim"
```

## Deconstruction in params, especially for props
```Javascript
const func = ({text, link}) => {
    console.log(text)
}

const prop = {
  text: "some text",
  link: "https://uiuc.hack4impact.org"
}

func(prop)
// prints "some text"
```

## Spread Operators (Three Dots)
```Javascript
// stolen https://dmitripavlutin.com/how-three-dots-changed-javascript/
let cold = ['autumn', 'winter'];  
let warm = ['spring', 'summer'];  
// construct an array
[...cold, ...warm] // => ['autumn', 'winter', 'spring', 'summer']
// function arguments from an array
cold.push(...warm);  
cold              // => ['autumn', 'winter', 'spring', 'summer']  
```

## Export
```Javascript
export default () => {
   // blah
}

// this is the same as... 
const func () = {
  // blah
}
export default func
```
## shorthand for immediate return
```Javascript
const func = () => {
   const x = (<p>HI</p>)
   return x
}
// same as..
const func = () => (<p>Hi</p>)
// as well as...
const func = () => <p>Hi</p>
// note the parenthesis
```
## Different Ways of writing React Components
```Javascript
import React from 'react'
class SomeComponent extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
           status: 1
        }
    }
    render() {
        return() {
            <div>{this.state.status}</div>
        }
    }
}
export default SomeComponent

// OR
const SomeComponent = (props) => (
    <div>{props}</div>
)
export default SomeComponent

// OR
export default (props) => (
     <div>props</div>
)

```