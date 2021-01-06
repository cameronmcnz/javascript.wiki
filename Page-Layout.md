```
<html>
<head>
<title>My Pickering</title>
<style>

.wrapper {
	display: flex;  
	flex-flow:  wrap;
	font-weight: bold;
	text-align: center;

}

.wrapper > * {
  padding: 10px;
  flex: 1 100%;
}


.nav {
	background: lightgrey;
}

.header {
	background: deepskyblue;
}

.footer {
	background: lightgreen;
}

.main {
	background: tomato;
	flex: 3 1;
}

.aside {
	background: gold;
	flex: 1 0;
}


</style>
</head>

<body>

<div class="wrapper">
	<nav class="nav">Nav</nav>
	<header class="header">Header</header>
	<aside class="aside aside-1">Aside 1</aside>
	<article class="article main">
		<p>This is the main element!</p>
	</article>
	<aside class="aside aside-2">Aside 2</aside>
	<footer class="footer">Footer</footer>
</div>



</body>
</html>

```