Structure of APP
- app will be Responive so that the client can view it on a pc but it will be native to Phone

Stucture of code
- code has been split into front end (client) and back end (server)
- we will be using React to pass informatiuon from back end to fron as well as to create a dynacmic clent side

Database
Migrations exammple
```
      table.increments('id')
      table.string('name')
      table.string('email')
      table.bigInteger('phone')
      table.integer('rate')
      table.string('image')
      table.string('description')
      table.string('dialect')
```
seed example
```
        {id: 1, 
        name: 'Rangi Toto',
        email: 'rangitoto@gmail.com',
        phone: 021020202020,
        rate: 50,
        image: 'images\heeni.png',
        description: 'Kia ora, Ko Rangitoto toku ingoa',
        dialect: 'NgaPuhi'
      }
```
