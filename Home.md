# Welcome to the project tech wiki!
## About
This project will be used for my back-end and front-end skills. In this project the purpose was to make a register & login function using node.js. This will be done with javascript using Mongodb and Heroku. In this wiki you can see what kind of packages I have used, my sources and things that I dit in this course. 

This project is about finding a partner with the same interest in starter Pokemon. When you're about to register you can pick either Bulbasaur, Charmander or Squirtle. When logged in you can see which pokemon you picked.
<section float="left">
<img src="https://github.com/markschuttehva/back-end-tech-21-22/blob/main/public/images/bulbasaur.png" width="150" alt="Bulbasaur">
<img src="https://github.com/markschuttehva/back-end-tech-21-22/blob/main/public/images/Charmander.png" width="150" alt="Charmander">
<img src="https://github.com/markschuttehva/back-end-tech-21-22/blob/main/public/images/squirtle.png" width="150" alt="Squirtle">
</section>

***

## Things I would like to do when continuing this project:
* Showing people that got the same interest in starter pokemon
* Adding an image as profile picture
* Make a logout

## Front-End
* Check to see if the passwords are the same.
```javascript
const password = document.getElementById('password')
const password2 = document.getElementById('password2')

function validate(){
	if (password != password2) {
		//message please fill in the same passwords
		window.alert('Please use the same password')
	}
```
* Check to see if every field has been filled.
```javascript
//function to check if every field has been filled
//checks the classes called login-input
//this is for the login-form
const loginInput = document.querySelectorAll(".login-input");
const loginArray = [...loginInput];

//this is for the register form
const registerInput = document.querySelectorAll(".register-input");
const registerArray = [...registerInput];
const pokemonSelected = document.querySelector('input[name = "pokemon"]:checked');

//whenever the mouse cursor leaves the field of a form
loginInput.forEach(item => item.addEventListener("blur", blur));
registerInput.forEach(item => item.addEventListener("blur", blur));

let errormessage = 0;
// const submitButton = document.getElementById("submit");

function blur(e) {
    //console.log(e.currentTarget.value);
    //whenever there is nothing filled inside a form field
    
    if (!e.currentTarget.value) {
        console.log("One of your fields is empty, please fill in all the fields.");
        e.currentTarget.style.background = "red";
        errormessage++;
        // submitButton.style.display = "none";
        // console.log(errormessage);
        alert("Please fill in all the fields");
    } else {
        e.currentTarget.style.color = "white";
        e.currentTarget.style.background = "rgba(0, 0, 0, 0)";
        errormessage--;
        // console.log(errormessage);
    }
    // if (errormessage == 0) {
    //     submitButton.style.display = "block";
    // }
}

```

Webapi used: https://pokeapi.co/
```javascript
const fetch = require('node-fetch')
async function onRegister(req, res) {
	//voor de apifunctie
	//Fetch de gegevens van alleen 1 pokemon, in dit geval bulbasaur
	//Gegevens zijn van alles en nogwat (afbeeldingen, moves, generatie en nog meer)
	const responseBulbasaur = await fetch('https://pokeapi.co/api/v2/pokemon/bulbasaur')
	const responseCharmander = await fetch('https://pokeapi.co/api/v2/pokemon/charmander')
	const responseSquirtle = await fetch('https://pokeapi.co/api/v2/pokemon/squirtle')
	//Wacht totdat gegevens geladen zijn
	const dataBulbasaur = await responseBulbasaur.json()
	const dataCharmander = await responseCharmander.json()
	const dataSquirtle = await responseSquirtle.json()

	//Kijken of de image meegaat
	console.log(dataBulbasaur.sprites.front_default)
	console.log(dataCharmander.sprites.front_default)
	console.log(dataSquirtle.sprites.front_default)

	res.render('register', {
		//Verstuur de data naar register form.
		bulbasaur: dataBulbasaur,
		charmander: dataCharmander,
		squirtle: dataSquirtle
	})
}
```
API used in hbs
- Used for name and image
<input type="radio" name="pokemon" value="{{bulbasaur.name}}" id="{{bulbasaur.name}}">
<label for="{{bulbasaur.name}}">
   <img src="{{bulbasaur.sprites.front_default}}" alt="{{bulbasaur.name}}">

```handlebars
    <head>
        <script src="js/checkfilled.js" defer></script>
        <script src="js/validatepw.js" defer></script>
    </head>
    <h1>Register</h1>
    <form action="/register" method="POST" id="form">
        <input type="text" name="name" id="name" placeholder="name" class="register-input">
        <input type="email" name="email" id="email" placeholder="Email" class="register-input">
        <input type="date" name="date" id="date" max="2002-01-01" placeholder="dd-mm-jjjj" class="register-input">
        <input type="password" name="password" id="password" placeholder="password" class="register-input password">
        <input type="password" name="password2" id="password2" placeholder="password" class="register-input password" onblur="validate()">
        <section class="select">
            <h2>Select a pokemon</h2>
            <input type="radio" name="pokemon" value="{{bulbasaur.name}}" id="{{bulbasaur.name}}">
            <label for="{{bulbasaur.name}}">
                <img src="{{bulbasaur.sprites.front_default}}" alt="{{bulbasaur.name}}">
            </label>
            <input type="radio" name="pokemon" value="{{charmander.name}}" id="{{charmander.name}}">
            <label for="{{charmander.name}}">
                <img src="{{charmander.sprites.front_default}}" alt="{{charmander.name}}">
            </label>
            <input type="radio" name="pokemon" value="{{squirtle.name}}" id="{{squirtle.name}}">
            <label for="{{squirtle.name}}">
                <img src="{{squirtle.sprites.front_default}}" alt="{{squirtle.name}}">
            </label>     
        </section>
        <button type="submit" class="submit" id="submit">Register</button>
    </form>
    <a href="/login">Login</a>
```

## Back-end
For the Back-end I made two things possible
1. Register - Putting values in the database using a form
2. Login - Using a session and receiving data from the database

## Build with
- HTML (Handlebars)
- CSS 
- Javascript


## Npm packages used:
* Bcrypt - For using encrypted passwords stored in the database
* Chalk - Fun to use for the terminal
* Express - For making a server
* Express-handlebars - Used for the templating engine
* Express-session - To use for users when they are logged in
* Handlebars - Used for the templating engine
* Heroku - Used for making the server run online
* Mongodb - Used for the database
* Mongoose - Used for the database
* Nodemon - Used for developing

### Source list:
* https://masteringjs.io/tutorials/mongoose/find-all
* https://www.npmjs.com/
* https://codeshack.io/basic-login-system-nodejs-express-mysql/
* https://github.com/
* https://mongodb.com/
* https://codepen.io/pen/
* https://id.heroku.com/
* https://stackoverflow.com/

### Documentation used:
* https://expressjs.com/en/api.html
* https://www.npmjs.com/package/bcrypt
* https://www.npmjs.com/package/express-handlebars

### Youtube:
* https://www.youtube.com/watch?v=MxfxiR8TVNU&ab_channel=JonnyKalambay
* https://www.youtube.com/watch?v=-RCnNyD0L-s&ab_channel=WebDevSimplified
