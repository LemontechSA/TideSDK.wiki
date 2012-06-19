## Overview

This guide demonstrates how to use the PHP module of the Titanium Desktop SDK, which allows developers to run PHP code from within their applications. The syntax for Titanium Desktop 1.1 and earlier as well as the newer Desktop 1.2.0.RC1 is described.

For details of how to call modules for Python and Ruby, see the [TLMT example|https://github.com/appcelerator/Documentation-Examples/tree/master/TLMT] in our github Documentation-Examples repository.


## Including PHP

There are a few ways to include PHP scripts on your Titanium pages.

The PHP module for each platform is bundled with PHP 5.3.1, and so your users are not required to install any extra dependencies to use your PHP code, but be aware that PHP 4 is not supported.

## Embedded PHP

To embed a php script in a Titanium page, use a script tag with {{text/php}} type.

{code:javascript}
<script type=text/php>
function my_php_function($item){
$result = array();
for ($index = 0; $index < $item->count(); $index++){
$result[] = $item[$index] + 2;
}
return $result;
}
</script>

<script>
alert(my_php_function([1, 2, 3, 4]));
</script>
{code}

### External PHP

#### Including External PHP for Titanium Desktop SDKs 1.1.0 and earlier

If you have a PHP source file that you want to include there are two ways to accomplish this:

{code:javascript}
<\!-\- method one \-->
<script type="text/php" src="my_file.php"/>

<\!-\- method two \-->
<script type="text/php">
include("my_other_file.php");
</script>
{code}

External PHP code has full access to the DOM and the Titanium object as usual. There is one important difference between the above approaches, however. When including PHP via the {{include}} or {{require}} commands, you should surround your code with {{<?php ?>}} tags but, conversely, when including via {{<script>}} tags, you should _not_ surround it with {{<?php ?>}} tags.

#### Including External PHP for Titanium Desktop 1.2.0.RC1 SDKs and later

{note}
At the time of writing, Ti Desktop SDK 1.2.0 is at a pre-release phase of development and, for this reason, is not officially supported.
{note}

With Titanium Desktop SDK 1.2.0.RC1 onwards, the syntax for calling PHP from javascript has changed. We now have a Titanium.include() function that aligns the Desktop API with the mobile SDKs.

The following is an example of the new syntax.

{code:html|title=index.html}
<html>
<head>
<title>Titanium Language Module Tester</title>
<script>
//Test php include
Titanium.include("php.php");
</script>

<script>
//We should be able to call a method from any of these three language files now
alert("PHP TEST: " + my_php_function([1, 2, 3, 4]));
</script>
<script>
function use_my_php_data(val)
{
window.alert(val)
}
</script>

</head>
<body style="background-color:#1c1c1c;margin:0">
<div style="border-top:1px solid #404040">
<div style="color:#fff;padding:10px">
Welcome to the Titanium Language Module Tester
</div>
</div>
</body>
</html>
{code}

{info}
Notice that there is no need for any block markers for PHP in this code (i.e., <?php ?>)
{info}

The php script named {{php.php}} that is included is shown below:

{code:php|title=php.php}
function my_php_function($item){
$result = array();
for ($index = 0; $index < $item->count(); $index++){
$result[] = $item[$index] + 2;
}
return $result;
}
{code}


## Preprocessed PHP

If you do surround your PHP code with {{<?php ?>}} and place it in a file that ends in the {{.php}} extension, it will be *preprocessed*. Preprocessed Titanium works very much like PHP code on an Apache server. The script contents are replaced with the script output before the content is rendered by the browser. Preprocessed PHP does not have access to the Titanium object and cannot interact directly with the DOM.

For example, you have a file named `test.php` with the contents:

{code:php}
<?php
echo("PHP preprocessed output\!");
?>
{code}

If you navigate your application to this file, the contents of the web view will be:

PHP preprocessed output\!


## The Kroll / PHP Bridge

Kroll is the underlying object and communication system in Titanium. It has its own object system and selection of types. Whenever you call Python from JavaScript or JavaScript from Python, your data will be flowing through Kroll.

### Numbers

Since all JavaScript Numeric variables are floating-point, when they are passed into PHP they will be converted into PHP doubles. JavaScript numerics are converted by value rather than converted by reference.

{code:javascript}
<script>
var globalNumber = 23;
</script>
<script type="text/php">
$globalNumber = 13; // globalNumber will change

function changeNumber($number){
global $globalNumber;
$number = 10; // globalNumber will not change
$globalNumber = 10; // globalNumber will change
}
changeNumber($globalNumber)
</script>
{code}

One important result of all Kroll numbers being floating point is that if you send a number into JavaScript and then back into PHP, that number will always be a PHP double.

### Booleans

JavaScript Booleans are also converted by value directly to a PHP boolean and vice-versa.

### Null and Undefined

JavaScript null and undefined both map to {{null}} in PHP. PHP {{null}} maps to {{null}} in JavaScript.

### Strings

JavaScript strings map to PHP strings and PHP strings map to JavaScript strings.

### Objects

Passing a JavaScript object to PHP involves wrapping the JavaScript object in a PHP object. This means that if you change a JavaScript object in PHP, that change will be reflected in the original object. When dealing with data that flows from one language context to another, it suffices to think of them as the same object.


{code:javascript}
<script>
var globalObject = new Object();
globalObject.foo = "string";
</script>
<script type="text/php">
$globalObject->foo = "string2"; # globalObject will change

function changeNumber($obj){
# obj is passed by reference so globalObject will change
$obj->foo = "string3";
}
changeNumber($globalObject)
</script>
{code}


PHP objects work the same way when moving to JavaScript. Here's an example:

{code:javascript}
<script type="text/php">
class MyObject {
public $publicVariable;

function \__construct(){
$this->publicVariable = "bar";
}

public function publicMethod(){
return "foo";
}
}

$globalObject = new MyObject()
</script>

<script>
alert(globalObject.publicVariable);
alert(globalObject.publicMethod());

globalObject.publicVariable = "propagain";
alert(globalObject.publicVariable);
</script>
{code}


### PHP arrays in JavaScript

PHP arrays, when passed to JavaScript, are Objects whose properties are just dict accesses. For instance:

{code:javascript}
<script type="text/php">
$globalObject = array();
$globalObject['foo'] = "string";
</script>

<script>
alert(globalObject.foo);
</script>
{code}


### JavaScript arrays in PHP

JavaScript arrays in PHP are wrapped in an object similar to an [ArrayObject|http://php.net/manual/en/class.arrayobject.php].

{code:javascript}
<script>
var globalArray = [1, 2, 3, 4];
</script>

<script type="text/php">
$globalArray->append(3);
$globalArray->append(4);
$window->alert($globalArray[0]);
</script>
{code}

## Examples

### JQuery + Titanium + PHP fun

Thanks to [funkatron|http://www.twitter.com/funkatron] for this nice mind blowing example:

{code:html}
<\!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN">
<html>
<head>
<script type="text/javascript" src="jquery-1.3.2.js"></script>
</head>
<body>
<div style="border-top:1px solid #404040">
<div style="padding:10px">
Welcome to Titanium
</div>
</div>

<form>
<input type="button" name="invokePHP"
value="Fade-in with PHP" id="invokePHP"/>
</form>

<div id="phpjQ" style="display:none; background-color:black; padding:10px">
This is PHP controlling jQuery
</div>

<script type="text/php">
$jQuery()->ready( function () use (&$jQuery) {

$jQuery('#invokePHP')->live('click', function () use (&$jQuery) {
$jQuery('#phpjQ')->css('color', 'red')->fadeIn(2000);
});

});
</script>
</body>
</html>
{code}

## Known Issues

### Known Issues for Titanium Desktop SDK 1.1.0 and earlier

# using echo to send output to the DOM doesn't seem to work
# Top-level classes can be accessed in `<script>` tags, but they must be prefixed by a top-level namespace specifier
{code:javascript}
<script type="text/php">
$x = new \SimpleXMLElement($someText);
</script>
{code}
# {{require_once}} does not seem to work properly. Tinu Coman suggested this workaround:
{code:php}
if(\!class_exists('MyClass')){
include "class1.php";
include "file2.php";
include "file3.php";
include "file4.php";
}
{code}

### Known Issues for Titanium Desktop SDK 1.2.0.RC1 and later

# using echo to send output to the DOM doesn't seem to work