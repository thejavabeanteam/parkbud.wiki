# Step One - Install `npm`
Make sure you have `npm` installed on your laptop! You can install it by going to the [official site](https://www.npmjs.com/get-npm).
> _As a reminder, `npm` is the package manager we worked with in Assignment 4_

# Step Two - Install `concurrent` and Dependencies
Now that you've installed the package manager, you're ready to install dependencies! Like we went over in Assignment 4, dependencies are the `npm` packages that our project depends on. The `project.json` file contains a list of all of the dependencies for our project, but it doesn’t actually install them--w need to run the `npm install` command.
> A project can have multiple `package.json` files, as long as they’re in different folders. In our case, we have two `package.json` files, one for the backend/server-side code and another for the frontend/client-side.

Since we have two `package.json` files, we'd have to run `npm install` twice. To avoid this, our project has a script called `sync` that installs the dependencies for the frontend and backend at the same time. Behind the scenes, the `sync` script depends on a package called `concurrently`.
> During your first local run of ParkBud, you'll have to install `concurrently` first before you can run the `sync` command. Open up the terminal and install it using this command: `npm install -g concurrently`

To install the dependencies automatically, run the `sync` script with the following command: `npm run sync`.

# Step Three - Create the Local PostgreSQL Database
In order to access ParkBud, we'll need some dummy data, like a test account. We'll also need a place to store the dummy data. All we need to do is create a local SQL databse to store the dummy data. We'll use PostgreSQL to create a local database. Then, the next step will handle the rest.

Be sure to [install PostgreSQL for your laptop's OS](https://wiki.postgresql.org/wiki/Detailed_installation_guides). Then, run the following command in the terminal: `createdb parkbud-dev`. 
Now the local database is ready to go!

# Step Four - Run The App Locally
Now that the dependencies for both the client and server have been installed, we can run ParkBud locally! To do so, go ahead and use this command: `npm run dev`. This will create a dummy user and add it to the database, and then run the backend and frontend code at the same time. Then, it'll open up your local copy of ParkBud at `localhost:3000`.

You can log in with the following credentials:
```
Email: bbronco@cpp.edu 
Password: billy
```