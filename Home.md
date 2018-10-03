## Welcome to the phpx wiki!
First of all, what is PHPX? It's a little php framework full of useful functions that makes website php back-end development a bit easier. Here you'll learn how to use it.

## Installation and project configuration
To install it you have to download it first from its [official repository](https://github.com/Malice1313/phpx), then in your future website's working directory, create a new folder, name it as you wish let's say phpx. Extract the phpx files you've just downloaded into that folder so that we have phpx.php in **website_directory/phpx/phpx.php**. Now we have to configure your project to run with phpx. Import the phpx.sql file into your server dabatase, this file should be located in **website_directory/phpx/phpx.sql**.

## How to use PHPX in your project
Open up your index.php and put this minimal code:
```
<?php
   //You have to include this file in each page
   include("phpx/phpx.php");
   //Call first in each page to init phpx
   //Pass the page file as parameter ("file.php", "home.php"...)
   phpx_start("index.php");
?>

<HTML>
   <HEAD>
      <?php
         //This inits automaticaly the header
         //Parameters are Page title, page author and page description
         phpx_head("Home", "Malice13", "Testpage for phpx framework");
         //Load here your js and css automatically from an array
         //Use like this:
         //phpx_loadCSS(array(
               "css/style1.css",
               "css/style2.css",
               "css/style3.css"
         //));
         //Or for javascript:
         //phpx_loadJS(array(
               "js/script1.css",
               "js/script2.css",
               "js/script3.css"
         //));
      ?>
   </HEAD>
   <BODY>
        <!--
           Following function prints a text depending on current language
        -->
	<center><h1 class='phpx_blue'><?php phpx_print(0); ?></h1></center>
   </BODY>
</HTML>
```
