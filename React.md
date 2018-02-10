React is a very popular library for creating user interfaces. React is component-based and declarative. It allows you to compose an interface built up with a bunch of small components, with each component having its own functionality and all the HTML/CSS/JS. The Component-based architecture is like same writing a regular program that is built up of a bunch of functions, but instead, you’re applying this to components, where you have multiple small components that build up the UI. This allows you to encapsulate complexity into components, and then bring together these components to build the overall interface. 

As an example, we create a Component called Demo, where it renders a `h1` and an `OtherComponent` component. 
```Javascript
import OtherComponent from './'
export default class Demo extends Component {
  state = {
    year: 2018
  }
  render() {
    return (
      <div>
        <h1>Hello World!</h1>
        <div>
          <OtherComponent year={this.state.year} />
          <p>Current Year: {this.state.year}</p>  
        </div>
      </div>
    )
  }
}
```
### Why React
Many of the applications we will be building will utilize React. This is because:
- Working with and manipulating the DOM is hard, especially for more complicated applications. 
- React is Javascript and has a very small API, allowing one to pick up very fast
- React is **declaritive**, meaning we describe User Interfaces with React and tell it what we want (not how to do it)
- You can use reusable, composable, and stateful components in React

Along with awesome, immutable state management in redux with React router to provide it with multiple pages, React is a powerful tool that we trust for building the Frontend for many of our applications.

## Explore More
- [Official Docs & Tutorial](https://reactjs.org/docs/hello-world.html)
- [Egghead Tutorial](https://egghead.io/courses/the-beginner-s-guide-to-reactjs)
- [create-react-app](https://github.com/facebook/create-react-app) - boilerplate code we usually build up from

