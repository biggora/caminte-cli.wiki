## A minimal express application

```
$ mkdir example-app
$ cd example-app
$ npx express-generator -f .
$ npm install
```

## Adding Caminte to the application

The application has a `package.json` now, which `caminte --init` needs.
What else it needs is the caminte CLI and the driver of the database.
This tutorial uses SQLite 3:

```
$ npm install --save caminte sqlite3
$ npm install --save-dev caminte-cli
```

CaminteJS has no driver of its own, so the driver of the database is
installed next to it. Let the CLI initialize the directory of the
project:

```
$ node_modules/.bin/caminte --init -a sqlite3
```

It creates the folders, the loader and the configuration, and runs
`npm install` at the end:

```
.
|
|-- models
|   `-- relations.js
|-- routes
|   `-- ...
|-- test
|   |-- model
|   |   `-- ...
|   |-- route
|   |   `-- ...
|   |-- unit
|   |   `-- ...
|   `-- tests.js
|-- db                     (with sqlite3: the database file)
|-- models.js
`-- database.js
```

## Implementing an app

As an example application we will create a very basic and simple todo tool, which allows the creation of users and the management of their tasks.

In order to create a maintainable application, we will put all the database logic into the models folder. When the application gets fired up, caminte will async the models with the database and afterwards start the server. This way we don't clutter the application while making use of caminte's features.
Add the following strings in `app.js`.
```js
var models = require('./models');
models.init(app);
```
All models of our application are located as separate files in the models folder. If you want to add a new model, just add it to this folder and everything will work automagically. Also you can use the caminte CLI's `caminte --model name [fields]`, [more details](https://github.com/biggora/caminte-cli#create-model)

## Create model and routes

```
$ node_modules/.bin/caminte --crud User active:bool name email password note:text created:date
```

Will be create two files:
```
.
|-- models
|   `-- UserModel.js
`-- routes
    `-- users.js
```
The file `routes/users.js` contains the logic for a request to load, create or delete the users from the database.
Add the following string in `app.js`.
```js
app.use('/users', require('./routes/users.js'));
```

## Start App

`models.js` calls `schema.autoupdate()` when the application starts with
`AUTOUPDATE` set, which creates the tables:

```
$ SET AUTOUPDATE=1 & npm start          (Windows)
$ AUTOUPDATE=1 npm start               (Linux, macOS)
```
