```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Pickering is Roshambo</title>
<style>
.wrapper {
  display: flex;  
  flex-flow: row wrap;
  font-weight: bold;
  text-align: center;
}

.wrapper > * {
  padding: 10px;
  flex: 1 100%;
}

.header {
  background: tomato;
}

.footer {
  background: lightgreen;
}

.main {
  text-align: left;
  background: deepskyblue;
}

.aside-1 {
  background: gold;
}

.aside-2 {
  background: hotpink;
}

@media all and (min-width: 600px) {
  .aside { flex: 1 0 0; }
  .aside-1 { order: 3; } 
  .main    { order: 2; }
  .aside-2 { order: 4; }
  .footer  { order: 1; }
}

@media all and (min-width: 800px) {
  .main    { flex: 3 0px; }
  .aside-1 { order: 1; } 
  .main    { order: 2; }
  .aside-2 { order: 3; }
  .footer  { order: 4; }
}


body {
  padding: 2em; 
}
</style>
</head>

<body>

<div class="wrapper">
	<nav class="nav">Nav</nav>
	<header class="header">Header</header>
	<aside class="aside aside-1">Aside 1</aside>
	<article class="article main">

<!-- ***************************************************** -->

	<div id="results" class="results"><b>Welcome to Roshambo Inc!</b></div>
	
	<p>Which one will it be?<p>
	<a href="#" onclick="playRoshambo('paper')">paper</a>
	<a href="#" onclick="playRoshambo('rock')">rock</a>
	<a href="#" onclick="playRoshambo('scissors')">scissors</a>
	<br/>
	
	<div id="results-1" class="results">  </div>
	
	<ol id="history" class="history"></ol>

<!-- ***************************************************** -->

	</article>
	<aside class="aside aside-2">Aside 2</aside>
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

	let listItems = "";
	
	for (gs in history) {
		listItems += "<li>" + history[gs].result + " : " 
		                    + history[gs].clientGesture + " : " 
							+ history[gs].timePlayed.toLocaleString()
							+ "</li>";
		console.log(history[gs].result + " : " + history[gs].clientGesture + " : " + history[gs].timePlayed);
	}
	
	document.getElementById('history').innerHTML = listItems;
	
	var x = document.getElementsByClassName("results");
	for (i = 0; i < x.length; i++) {
		x[i].innerHTML = gameSummary.result;
	}
	
	
}

</script>


</body>
</html>







```