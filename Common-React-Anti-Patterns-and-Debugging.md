## Common React Anti-patterns and Debugging
This read is highly recommended if you are just beginning to work with React. Many common problems arise to all developers working with this new paradigm of UI development.

### use setState()



### setState() is asyncrhounous 



### `.bind` vs Arrow Functions
Arrow functions auto bind :) One of the first things that may happen is using the `.bind` operator on class functions that handle events from HTML elements such as buttons or input forms. This is because the compiler, Babel, will return an error message yelling at you to `bind` this certain function. You may end up with something like this:
```Javascript
class MyComponent extends React.Component {
    constructor(props){
        super(props)
    }
    handleClick(event) {
        console.log("button was clicked")
    }
    render() {
        return(
            <button onClick={this.handleClick.bind()}>Click Me!</button>
        )
    }
}
```
This works and compiles! However, the function `handleClick()` is binded to the class everytime the state changes and the Component is re-rendered, which happens quite a bit. To fix it you may do inside the constructor:
```javascript
handleClick.bind()
```
However, why not remove that line and instead use Arrow functions. 
```Javascript
class MyComponent extends React.Component {
    handleClick = (event) => {
        console.log("button was clicked")
    }
    render() {
        return(
            <button onClick={this.handleClick}>Click Me!</button>
        )
    }
}
```
### Props vs State
As a rule of thumb, if a certain prop that you pass into a Component *does not* change inside that Component, directly access props and do not set a state attribute to equal that prop. For example, say we have a Parent Component that passes a prop to a text box Component that will display that prop value. 
```Javascript 
class ParentComponent extends React.Component {
    render() {
        return(
            <TextBoxComponent text="Hi, I'm text"/>
        )
    }
}
```
Now, to write the `TextBoxComponent`, one may decide to set `this.state.text` equal to `this.props.text` and then access `this.state.text` in `render`
```Javascript
class TextBoxComponent extends React.Component{
    constructor(props){
        this.state = {
            text: this.props.text
        }
    }
    render() {
        return (
            <div>
                <p>{ this.state.text }</p>
            </div>
        )
    }
}
```
However, the state is useless in this scenario because there is no other logic in changing the displayed text inside `TextBoxComponent`. In addition, if `ParentComponent` has additional logic that changes the value of the prop passed into `TextBoxComponent`, we will see that the text doesn't change. Let's step through this. Say `ParentComponent` has an array of words where one of the words will be randomly picked everytime a button is pressed.
```Javascript 
class ParentComponent extends React.Component {
    constructor(props){
        super(props)
        this.words = ['bananas11,  ]
        this.state = {
            textPassedIn: 
        }
    }
    render() {
        return(
            <div>
                <TextBoxComponent text="Hi, I'm text"/>
                <button onClick={this.changeText}>Random Word!</button>
            </div>
        )
    }
}
```




Thus, instead, in the render function, you can directly access the props like this:
```Javascript
render(){
    return (
        <div>
            <p>{ this.props.text }</p>
        </div>
    )
}
```
Now, if you have a button that's changing the text inside the `<p>` tags, then you would use the state because there is additional logic in `TextBoxComponent`.
```Javascript
class TextBoxComponent extends React.Component{
    state = {
        text: this.props.text
    }
    handleClick = (event) => {
        this.setState(prevState,{
            text: prevState + "1"
        })
    }
    render() {
        return (
            <div>
                <p>{ this.state.text }</p>
                <button onClick={this.handleClick}>Click Me!</button>
            </div>
        )
    }
}
```
Note that you could don't need to use the constructor to intialize `this.state`.
### Debugging
Much of debugging react is dealing with Components not re-rendering. If something is not changing when it's supposed to, or it's not rendering, check your state and how you change it. Is your element using props instead of the state? Are you correctly doing everything that was mentioned above? 