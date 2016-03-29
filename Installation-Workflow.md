1. Clone the Drywall repository
2. Download mongodb
3. Run 
    `mongod --dbpath="A path of your choice where you want to keep your database(local)";`
mongod is the database server which runs on 27017 port.
4. Now run `mongo` client from a different terminal. Enter `>db`, the output will be `test`. That means the current database is test. Now type `use drywall`. It will create the database 'drywall' and the current db will switch to drywall.
5. Enter the root credential for the system. 
```js
db.admingroups.insert({ _id: 'root', name: 'Root' });
db.admins.insert({ name: {first: 'Root', last: 'Admin', full: 'Root Admin'}, groups: ['root'] });
var rootAdmin = db.admins.findOne();
db.users.save({ username: 'root', isActive: 'yes', email: 'your@email.addy', roles: {admin: rootAdmin._id} });
var rootUser = db.users.findOne();
rootAdmin.user = { id: rootUser._id, name: rootUser.username };
db.admins.save(rootAdmin);
```

6. Install nodejs from the official website. NPM which is the package manager for node, also gets installed with node.
7. Go back to drywall, Open the cloned repository in some IDE, we are using WebStrom by JetBrains. Click on Terminal option. Then give the command `npm install`. It will install all the dependencies rather the packages needed to run the application mentioned in the package.json file. There will be no issues installing all the dependencies except from "bcrypt" which has further dependency list such as Python.
8. After npm installation is over, again give command `npm start` from the same terminal. It will show that server is running on port 3000.
9. go to your browser, open "localhost:3000", you should get the home page for drywall.
10. Choose the option forget password, supply your email id which you have registered in the db as a root. you will get a link from MY eamil id asking you to reset the password. Go with the flow. You are now the admin.
11. Now register a new user, and check out the home page for patients.


