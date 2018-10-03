## Welcome to the phpx wiki!
First of all, what is PHPX? It's a little php framework full of useful functions that makes website php back-end development a bit easier. Here you'll learn how to use it.

## Installation and project configuration
To install it you have to download it first from its [official repository](https://github.com/Malice1313/phpx), then in your future website's working directory, create a new folder, name it as you wish let's say phpx. Extract the phpx files you've just downloaded into that folder so that we have phpx.php in **website_directory/phpx/phpx.php**. Now we have to configure your project to run with phpx. Import the phpx.sql file into your server dabatase, this file should be located in **website_directory/phpx/phpx.sql**.

## How to use PHPX in your project
Open up your index.php located in **website_directory/index.php**, we need to tell each file like index.php you use to work with phpx as like this:

`<?php`
	`include("phpx/phpx.php");
         phpx_start("index.php");`
`?>`

`<HTML>`
	`<HEAD>`
		`<?php`
			`phpx_head("Home", "Malice13", "Testpage for phpx framework");`
			`//Load js and css`
			`///phpx_loadCSS($css_array);`
			`//phpx_loadJS($js_array);`
		`?>`
	`</HEAD>`
	`<BODY>`
		`<center><h1 class='phpx_blue'><?php phpx_print(0); ?></h1></center>`
	`</BODY>`
`</HTML>`

