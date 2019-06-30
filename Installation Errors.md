# Installation Errors #

After installing **postgresql** and **pgadmin4** using **Homebrew** with these Linux Commands:

```
brew install postgresql

brew cask install pgadmin4
```

### A blank page appears on the local webpage. ###
Here is the Error:

![Screen Shot 2019-05-15 at 5.40.02 PM.png](https://bitbucket.org/repo/48K5gny/images/3602931203-Screen%20Shot%202019-05-15%20at%205.40.02%20PM.png)

 Before running the brew commands listed above, running the webpage worked perfectly. 

## Some information on `Node-sass` that might help.

**Try:** `yarn list node-sass` 

```
$ yarn list node-sass
yarn list v1.7.0
warning Filtering by arguments is deprecated. Please use the pattern option instead.
└─ node-sass@4.9.0
```

**Try:**

```
rm -rf node_modules
yarn cache clean
```

Checkout the [node-sass Troubleshooting github wiki page](https://github.com/sass/node-sass/blob/master/TROUBLESHOOTING.md#debugging-installation-issues).

```

Node-sass is a library that provides binding for Node.js to LibSass, 
the C version of the popular stylesheet preprocessor, Sass. 
It allows you to natively compile .scss files to css 
at incredible speed and automatically via a connect middleware.

```

![node-sass-pic.PNG](https://bitbucket.org/repo/48K5gny/images/4224095157-node-sass-pic.PNG)

 





--------------------------------------------------------------------------------------------------------------------




##pgAdmin4 


```

./mvnw liquidbase:update

```

`BUILD FAILURE` because "No plugin found for prefix `liquidbase`"

![liquidbase error.PNG](https://bitbucket.org/repo/48K5gny/images/2203257510-liquidbase%20error.PNG)

## Issue using "yarn start" command after connecting Java with database

After the initial installation, I was able to open the Go Home Notes page with yarn start. After successfully connecting Java with the database, yarn start no longer works. The issue lies within the local host as seen in the "address already in use."
![Screen Shot 2019-05-15 at 9.57.48 PM.png](https://bitbucket.org/repo/48K5gny/images/176442569-Screen%20Shot%202019-05-15%20at%209.57.48%20PM.png)