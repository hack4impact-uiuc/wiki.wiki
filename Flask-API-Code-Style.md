# Flask API Code Style

Flask provides many ways to write endpoints, but here are the conventions H4I projects should follow:

### 1) Write your endpoint logic under the route decorator

```python
# bad
def get_users():
    data = {
        'users': db.get('users')
    }
    return create_response(data)

@app.route('/users', methods = ['GET'])
def users():
    if request.method == 'GET':
        return get_users()

# good
@app.route('/users', methods = ['GET'])
def get_users():
    data = {
        'users': db.get('users')
    }
    return create_response(data)
```

**Why?** 

Although it's generally good practice to isolate functions for specific tasks, in this case, we don't want to decouple the endpoint logic with the endpoint declaration (the decorator). Doing so adds an unnecessary layer of indirection.

### 2) Write the logic for only one request type per endpoint. You can create multiple endpoint declarations for the same endpoint url.

```python
# bad
@app.route('/users', methods = ['GET', 'POST'])
def users():
    if request.method == 'GET':
        return create_response({ 'users': db.get('users') })
    if request.method == 'POST':
        body = request.get_json()
        user = db.create('users', body)
        return create_response({ 'user': user }, status=201)

# good
@app.route('/users', methods = ['GET'])
def get_all_users():
    return create_response({ 'users': db.get('users') })

@app.route('/users', methods = ['POST'])
def get_all_users():
    body = request.get_json()
    user = db.create('users', body)
    return create_response({ 'user': user }, status=201)
```

**Why?** 

We want to have good separation of concerns to maximize code readability. When reading a flask view file, you want to be able to quickly match an endpoint + type of request with its response logic. Grouping all the types of requests makes it harder to identify the corresponding response logic. However, we still want to maintain coupling between the endpoint logic and declaration, which is why we shouldn't take the approach that was deemed bad in #1.

### 3) Use constants for endpoint urls
```python
# bad
@app.route('/users', methods = ['GET'])
def get_all_users():
    return create_response({ 'users': db.get('users') })

@app.route('/users/<id>', methods = ['GET'])
def get_user_by_id():
    return create_response({ 'users': db.get_by_id('users', int(id)) })

@app.route('/users', methods = ['POST'])
def get_all_users():
    body = request.get_json()
    user = db.create('users', body)
    return create_response({ 'user': user }, status=201)

# good
USERS_URL = '/users'
USERS_ID_URL = '/users/<id>'

@app.route(USERS_URL, methods = ['GET'])
def get_all_users():
    return create_response({ 'users': db.get('users') })

@app.route(USERS_ID_URL, methods = ['GET'])
def get_user_by_id():
    return create_response({ 'users': db.get_by_id('users', int(id)) })

@app.route(USERS_URL, methods = ['POST'])
def get_all_users():
    body = request.get_json()
    user = db.create('users', body)
    return create_response({ 'user': user }, status=201)
```
Note: This convention was not used in the first two examples because this rule is introduced afterwards.

**Why?** 

First, this explicitly states all the endpoint urls that will be used in the flask view file at the top. Anyone reading the code will know exactly which part of the overall API this view covers without having to scan the entire file. 

Second, creating a binding to a constant string defined elsewhere prevents typos and creating sneaky bugs (a typo will compile without errors but won't work as expected during runtime, whereas a typo of a variable will throw an error that is easy to track). 

Third, especially because of convention #2, it is more likely to create typos when the same string (by value) is created multiple times. 

### More on coding style
If you are interested in general coding style, what makes good and bad code, what is considered good practice, and _why_ (which you should be), here are some resources to look into. Note that these are very high level and don't focus on language/framework specific things. They cover more about the _why_ sections of our flask conventions:
* ["The Fundamental Theorem of Software Engineering"](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)
* [Indirection vs Abstraction](https://softwareengineering.stackexchange.com/questions/111756/what-is-the-difference-between-layer-of-abstraction-and-level-of-indirection)
* [Separation of Concerns](https://youtu.be/0ZNIQOO2sfA)
* [Coupling and Cohesion](https://stackoverflow.com/questions/39946/coupling-and-cohesion)
* [High Cohesion and Low Coupling](https://stackoverflow.com/questions/3085285/cohesion-coupling)