# Databases
(taken from [Upenn's wiki](https://github.com/hack4impact/wiki/blob/master/tech/databases/databases.md) with slight changes)

Look into [flask-boilerplate's wiki](https://github.com/tko22/flask-boilerplate/wiki/Database-Interactions) for more Flask/SQLAlchemy specific database interactions as well as [database troubleshooting](https://github.com/tko22/flask-boilerplate/wiki/Troubleshooting).
## What is a database?
* A **database** is a collection of organized information. In SQLAlchemy, which is the database system we use for Flask, you can think of this as a giant-ass excel sheet.

* A **row** is an entry in the database.

* A **column** can be thought of as a property/attribute of an entry.

<img src="https://raw.githubusercontent.com/hack4impact/wiki/master/tech/databases/databases-row-column.png?token=AadJjdXzy1lwI33VY60-CabbC0NTLV0Yks5cDvtswA%3D%3D" alt="Database Rows & Columns" width="750" />

* A **table** is a group of entries.
    * Each table should have a different set of columns.
    * Tables are a way of encoding logical separation of entries in your database.

<img src="https://github.com/hack4impact/wiki/blob/master/tech/databases/databases-tables.png" alt="Database Tables" width="200" />

Download [TablePlus](https://tableplus.io/) for Mac or [SQLelectron](https://sqlectron.github.io/) for a gui client view of SQL databases. 

## What is SQLAlchemy?
* First, we need to know what **SQL**, or **Structured Query Language** is. As the name suggests, it's a language that allows us to communicate with a database and perform tons of operations (select, update, delete, insert, create a record, alter a record, create a table, alter a table, drop a table, etc.)

* **MySQL, SQLite,** and **PostgresQL** are all different implementations of the same **SQL** way of interacting with a database. But we use **SQLAlchemy.**

* SQLAlchemy uses an **ORM**, or **Object Relational Mapping**, which allows us to think about database entries as object instances, columns as properties of objects, and tables as data structures that store object instances.

## What are models?

* **Models** allow us to consistently define properties for our objects. Flask and SQLAlchemy help us associate our user-defined models to tables.

* To create a new model in Flask-Base, add a new file under `app/models/`. For instance, let's say I want to create a `Book` model. I would create a file `book.py` under `app/models/` with the following code:
    ```py
    from .. import db

    class Book(db.Model):
        __tablename__ = "books"
        id = db.Column(db.Integer, primary_key=True)
        title = db.Column(db.Text)
        rating = db.Column(db.Float)
    ```

* `__tablename__` allows us to specify the name of our table. If we don't include this field, SQLAlchemy automatically generates our table name from our class name. Basically, it converts something like "BookReview" to "book_review".

* `id` is a unique **primary key**, which SQLAlchemy automatically generates for us. This guarantees that our entries are unique.

* Make sure to include an `import` statement for your model using the filename in `app/models/__init__.py`. This enables us to make all defined models members of the models module (as opposed to just their python files.) For instance:
    ```py
    from .book import *
    ```

## Basic Operations

* To create all tables:
```py
db.create_all()
```

* To delete all tables:
```py
db.drop_all()
```

* To create an object instance of your model:
```py
lean_in = Book(title='Lean In', rating=4.5)
originals = Book(title='Originals', rating=4.3)
```

* To change the property of your object:
```py
lean_in.rating = 4.6
originals.title = 'Originals: How Non-Conformists Move the World'
```
Note: A better method could be to include getter and setter methods in your model to ensure that invariants are enforced.

* To add and commit an entry to your database:
```py
db.session.add(lean_in)
db.session.add(originals)
db.session.commit()
```
Note: `add` tracks changes, but objects are not actually saved to your database until you `commit`. This is pretty similar to git!

* To delete an entry from your database:
```py
db.session.delete(lean_in)
db.session.commit()
```

## Basic Querying

* A *query* is performed with a query object, which gives us many useful methods and filters to work with.
```py
books_query = Book.query
```

* To access all entries in our database as a list:
```py
books_query.all()
```

* To filter through entries by keywords, use `filter_by`:
```py
filtered_query = books_query.filter_by(title='Lean In')
```

* We can also perform more complex filters using `filter` such as:

    ```py
    # books with a rating greater or equal to 4
    books_query.filter(Book.rating>=4)

    # books with a rating between 3 and 4
    books_query.filter(and_(Book.rating>3, Book.rating<4)
    ```
Here are some more useful [filter methods](http://infohost.nmt.edu/~shipman/soft/sqlalchemy/web/query-filter.html). Note that `filter_by` and `filter` both return `query` objects.

* To count the number of objects in your query:
```py
books_query.count()
```

* To limit the query to a specific number of objects:
```py
books_query.limit(5)
```

* To get the first object in the query:
```py
books_query.first()
```

* To access an entry with a primary key:
```py
books_query.get(1)      # where 1 is the primary id
```

* Check out the [SQLAlchemy Query API documentation](http://docs.sqlalchemy.org/en/latest/orm/query.html) for all the related query methods.

## Relationships

* Relational database systems such as SQLAlchemy don't make it easy for us to store things like lists in columns. Instead, we default to creating a separate table and forming a **relationship**.

* For instance, if we wanted to add a field of genres for our books, since books can have multiple genres, we would want to create a new table. Then, we would associate our genres table to our books table.

* There are a couple types of relationships, which are covered in [SQLAlchemy's Basic Relationship Patterns Documentation](http://docs.sqlalchemy.org/en/latest/orm/basic_relationships.html):
    * One-to-One (1-1)
    * One-to-Many (1-M)
    * Many-to-One (M-1)
    * Many-to-Many (M-M)


* Note: The difference between 1-M and M-1 is that in a 1-M relationship we can access the associated "many" objects as an attribute from the "one" table whereas in a M-1 relationship we can access the associated "one" object from the "many" table. In most cases however, you should set up a bidirectional relationship (this is done in the following guides.)


* Reference this [SQLAlchemy Relationships Guide](http://www.ergo.io/blog/sqlalchemy-relationships-from-beginner-to-advanced/) to learn how to set up various relationships between tables. Additionally, check out the last few pages of [Abhi's(from UPenn) slides on databases](databases-slides.pdf) from his office hours for annotations explaining snippets of code found in the aforementioned guide.