# FAQs
a list
## My form isn't making an HTTP API request when it's submitted?
By default, the form tries to submit itself by calling the URL you are at and having the form inputs as the parameters. You need to prevent this default action by using `event.preventDefault()`
```Javascript
class MyComponent extends React.Component {

    submitForm = e => {
         e.preventDefault()
         // handle submission    
    }
    render {
         render() {
             <form onSubmit={this.submitForm}>
                  <div>
                        <label htmlFor="name_input">Lesson Worksheet: </label>
                        <input id="name_input" name="name" value={this.state.name} onChange={this.handleChange} />
                  </div>         
             </form> 
    }
}
```
