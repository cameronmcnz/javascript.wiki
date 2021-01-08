# Playing with Bootstrap 5

Load the page into a text editor and view the page in a browser.

Uncomment the link to bootstrap and refresh the page. You just experienced a 'reset.'

Uncomment the font style. Refresh the page again.

Note the differences between this file and yesterday's [responsive page](https://github.com/cameronmcnz/javascript/wiki/Pickering-is-Roshambo).


````
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Pickering is Roshambo</title>
<!--
     <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/5.0.0-alpha1/css/bootstrap.min.css" integrity="sha384-r4NyP46KrjDleawBgD5tp8Y7UzmLA05oM1iAEQ17CSuDqnUK2+k9luXQOfXJCJ4I" crossorigin="anonymous">
-->
<style>

.header {
  background: #7ADEFF;
}

.footer {
  background: #C4D494;
}

.main {
  text-align: left;
  background: whitesmoke;
}

.aside-nav {
  background: #FFCB05;
}

.aside-promos {
  background: #FFEEBB;
}
.orange-divider {
  height:.5rem;
  background: #FF583B;
}

body {
  padding: 1em; 
  /* font-family: 'Rock Salt', cursive; */
}


</style>
</head>

<body>

<div class="wrapper">

	<nav class="nav">Nav</nav>
	
	<header class="header">Header</header>
	
	<div class="orange-divider" ></div>
	
	<aside class="aside aside-nav">Aside 1</aside>
	
	<article class="article main">

<!-- ***************************************************** -->

	<div id="welcome">
	<h1>Welcome to Roshambo Inc!</h1>
	<p>Which one will it be?</p>

	<a href="#" onclick="playRoshambo('paper')">paper</a>
	<a href="#" onclick="playRoshambo('rock')">rock</a>
	<a href="#" onclick="playRoshambo('scissors')">scissors</a>

	<div id="results-1" class="results"></div>
	<div id="history" class="history"></div>
	</div>

<!-- ***************************************************** -->

	</article>
	
	<aside class="aside aside-promos">Aside 2</aside>
	
	<div class="orange-divider" ></div>
	
	<footer class="footer">Footer</footer>
</div>

<script>

let history = new Array();

//server always chooses rock
playRoshambo = function(clientGesture){
	if (clientGesture=='paper') {
		result = "win";
	}
	if (clientGesture=='rock') {
		result = "tie";
	}
	if (clientGesture=='scissors') {
		result = "lose";
	}	

	gameSummary = new Object();
	gameSummary.result = result;
	gameSummary.clientGesture = clientGesture;
	gameSummary.serverGesture = "rock";
	gameSummary.timePlayed = new Date();
	
	history.push(gameSummary);

	var listItems = "";
	for (gs in history) {
		console.log(history[gs].result + " : " + history[gs].clientGesture + " : " + history[gs].timePlayed);
		listItems += "<div>" + history[gs].result + " : " 
					+ history[gs].clientGesture + " : " 
					+ history[gs].timePlayed.toLocaleString()
					+ "</div>";
	}
	document.getElementById('history').innerHTML = listItems;
	var x = document.getElementsByClassName("results");
	for (i = 0; i < x.length; i++) {
		x[i].innerHTML = "<p>" + gameSummary.result + "</p>";
	}
	
	
}

</script>


</body>
</html>


````
## Rows

Add content that should display in a common row with row tags:

`<div class="row">`

## Layouts

Add customized classes to stylize the aside and section elements:

`class="aside aside-nav d-none d-md-block col-sm-1 col-md-2 col-lg-3 col-xl-4"`


## Navigation

Here's some navigation to add to the page:

````
<nav class="navbar navbar-expand-lg navbar-light  bg-light">
 <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNavDropdown">
   <span class="navbar-toggler-icon"></span>
   </button>
   <div class="collapse navbar-collapse" id="navbarNavDropdown">
	  <ul class="navbar-nav ml-auto">
		 <li class="nav-item active">
			<a class="nav-link" href="https://www.pickeringisspringfield.com">
			Home</a>
		 </li>
	  </ul>
   </div>
</nav>
````

## Header

Add an image to the header and refresh the page:

`<img src="https://pickeringisspringfield.com/images/banner.gif" class="img-fluid"/>`

Add the following class to make the image responsive:

`<img src="https://pickeringisspringfield.com/images/banner.gif" class="img-fluid"/>`






